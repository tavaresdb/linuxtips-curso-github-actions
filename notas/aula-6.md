# Continuous Integration
A integração contínua garante que, a cada mudança no código, um processo automatizado valide se essa mudança pode ser integrada com segurança. O código compila, a imagem é construída, as verificações de qualidade e segurança passam e o artefato final fica pronto para ser entregue.

Quanto mais cedo um problema é detectado nesse fluxo, mais barato e simples é corrigi-lo. Por isso o CI costuma ser a primeira grnade etapa de um pipeline, antes de qualquer entrega em ambientes.

## Qual o motivo de utilizar workflow reutilizável?
Imagine o cenário onde haja necessidade de criar pipelines de Terraform para dois ambientes diferentes, ECS e EKS. Sem reusable workflows, precisaríamos duplicar o mesmo código de pipeline nos dois repositórios. Qualquer correção ou melhoria teria que ser replicada manualmente nos dois lugares.

A solução é criar um repositório central com o workflow reutilizável. Os repositórios de infraestrutura ficam apenas com um workflow chamador, que invoca o reutilizável e passa os parâmetros específicos de cada ambiente. Qualquer melhoria feita no workflow central passa a valer para todos que o utilizam.

![](img/reusable-workflows.png)

## Workflow reutilizável vs Action
A sintaxe de chamada é parecida com a de uma action, mas os dois têm papéis diferentes.

|            | Action                     | Workflow reutilizável                       
|------------|----------------------------|---------------------------------------------
| Escopo     | Uma tarefa unitária        | Um workflow completo
| Uso        | Step dentro de um job      | Um workflow completo com um ou mais jobs
| Publicação | Marketplace ou repositório | Repositório, referenciado por outro workflow

Uma action resolve uma função específica, como fazer login em um registry ou instalar uma ferramenta. Um workflow reutilizável organiza um processo completo, com vários steps que não precisam ter relação direta entre si, como validar, planejar e aplicar Terraform.

## Do lado chamador
O workflow chamador referencia o reutilizável com a chave `uses`, no formato: `uses: org/repo/.github/workflows/content.yml@version`.

Além de referenciar o arquivo, o chamador envia dois tipos de dado:
- `inputs`: variáveis, valores fixos, caminhos de arquivos de configuração ou qualquer parâmetro que o reutilizável precise para funcionar.
- `secrets`: tokens, credenciais de nuvem e outros valores sensíveis. Eles são lidos dos secrets do GitHub e não ficam expostos no código.

## Do lado reutilizável
O workflow reutilizável precisa declarar o gatilho `workflow_call`. Sem ele, o workflow não pode ser disparado por outro workflow. É dentro dessa chave que você declara os inputs e os secrets que ele espera receber, com descrição, tipo, valor padrão e obrigatoriedade.

```yaml
on:
  workflow_call:
    inputs:
      environment:
        description: "Ambiente alvo"
        required: true
        type: string
    secrets:
      aws_access_key:
        description: "Chave de acesso AWS"
        required: true
```

## Atenção aos segredos
Este é o ponto que gera mais confusão na prática. Segredos e variáveis criados diretamente no repositório do workflow reutilizável não ficam disponíveis para ele quando é chamado por outro repositório.

O motivo é direto: o workflow reutilizável não roda no repositório onde está guardado. Ele é executado como um subprocesso do repositório chamador. O contexto de execução, incluindo secrets, é o do chamador, não o do reutilizável.

Então, se você salvar um secret chamado `AWS_ACCESS_KEY` apenas no repositório do workflow reutilizável e tentar referenciá-lo dentro dele sem declará-lo como secret no `workflow_call`, ele simplesmente não existirá durante a execução.

Para que um secret chegue ao reutilizável, o fluxo precisa ser:

1. O secret está salvo no repositório chamador ou na organização.
2. O chamador declara explicitamente que vai passar esse secret para o reutilizável.
3. O reutilizável declara que espera receber esse secret em `workflow_call.secrets`.
4. O reutilizável usa o secret via ${{ secrets.NOME_DO_SECRET }} dentro dos seus jobs.

Qualquer quebra nessa cadeia faz o valor chegar vazio.

### Secrets herdados automaticamente com `secrets: inherit`
O GitHub oferece uma forma de passar todos os secrets do chamador para o reutilizável sem precisar declará-los um a um. No workflow chamador, você usa:

```yaml
jobs:
  terraform:
    uses: org/repo/.github/workflows/terraform.yml@main
    secrets: inherit
```

Isso é útil quando o número de secrets é grande, mas reduz a visibilidade sobre o que está sendo passado. Em ambientes com requisitos de auditoria mais rígidos, prefira declarar cada secret explicitamente.

## Criando o workflow do Terraform
> Antes de criar o workflow, precisamos preparar a AWS para aceitar tokens emitidos pelo GitHub.

A abordagem com OIDC é preferível a armazenar uma `AWS_ACCESS_KEY_ID` e uma `AWS_SECRET_ACCESS_KEY` como secrets, porque não exige credenciais de longa duração. O workflow obtém credenciais temporárias por meio de uma relação de confiança entre GitHub e AWS: o GitHub emite um token JWT assinado, a AWS valida esse token contra o Identity Provider cadastrado e, se tudo bater, emite credenciais temporárias para o job.

No console da AWS, em IAM > Roles, é necessário criar uma nova role usando Custom Trust Policy. A policy define quem pode assumir a role. No exemplo à seguir, a condição libera todos os repositórios do usuário:

```json
{
  "Version": "2026-12-08",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::MY_ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringLike": {
          "token.actions.githubusercontent.com:sub": "repo:MY_USER/*"
        },
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        }
      }
    }
  ]
}
```

> - É necessário substituir *MY_ACCOUNT_ID* pelo ID da conta AWS e *MY_USER* pelo nome de usuário no GitHub. Em produção é importante restrigir o campo `sub` aos repositórios específicos que precisam de acesso (por exemplo, repo:MY_USER/my-repo:*) e limitar as permissões da role ao mínimo necessário. Pra fins de aprendizado, a role recebeu `AdministratorAccess` apenas para simplificar os testes.
> - Ao configurar a Trust Policy, verifique o formato da claim sub emitida pelo GitHub. Em repositórios que utilizam identificadores imutáveis, o valor pode seguir o padrão repo:MY_USER@OWNER_ID/MY_REPO@REPO_ID:ref:refs/heads/main. Nesse cenário, a condição repo:MY_USER/* não será atendida, sendo necessário ajustá-la para repo:MY_USER@OWNER_ID/* ou restringi-la ao repositório e à branch desejados. Ao decorrer dos testes me deparei com o erro 'Not authorized to perform sts:AssumeRoleWithWebIdentity' e temporariamente precisei adicionar um step anterior a autenticação para facilitar o debug, conforme exemplo:
> ```yml
>    - name: Debug OIDC
>      uses: actions/github-script@v7
>      with:
>        script: |
>          const token = await core.getIDToken('sts.amazonaws.com');
>    
>          const payload = JSON.parse(
>            Buffer.from(token.split('.')[1], 'base64url').toString()
>          );
>    
>          console.log('Subject:', payload.sub);
>          console.log('Audience:', payload.aud);
> ```

Defina um nome à role, como **OIDCGithubAccessRole**, e anote o ARN gerado. Iremos usá-lo como secret (`AWS_ROLE_TO_ASSUME`) no repositório do GitHub (do lado chamador).

Sem o Identity Provider cadastrado na AWS, a autenticação OIDC falha. Vá em IAM > Identity Providers, clique em Add provider e preencha:
- Provider type: OpenID Connect
- Provider URL: https://token.actions.githubusercontent.com
- Audience: sts.amazonaws.com

Clique em Add provider. Esse passo é necessário para que a AWS saiba validar os tokens emitidos pelo GitHub.

Do lado reutilizável, atente-se ao seguinte:
- Caso trabalhe com um repositório privado, atente-se a opção `Accessible from repositories owned by the user` em Settings > Actions > General. Caso essa opção não esteja selecionada, o repositório chamador receberá um erro de permissão ao entar usar o `uses`.

## Outros
- Repositório chamador: https://github.com/tavaresdb/linuxtips-tips-project
- Repositório reutilizável: https://github.com/tavaresdb/linuxtips-terraform-reusable

# Continuous Delivery / Deployment
A sigla CD pode se referir a duas práticas diferentes:

- Continuous Delivery (entrega contínua): todo o processo de colocar uma nova versão da aplicação no ambiente é automatizado. A diferença é que existe uma aprovação no meio do caminho: alguém decide quando a entrega acontece, seja por meio de um workflow dispatch, seja aprovando uma etapa antes do deploy.
- Continuous Deployment (implantação contínua): o processo vai de ponta a ponta sem nenhuma intervenção humana. Um merge ou commit dispara o CI, que executa build, testes e verificações, e, se tudo passar, o deploy acontece automaticamente, sem workflow dispatch, sem gateways de aprovação, sem nenhuma intervenção manual.

A diferença prática entre os dois modelos é pequena do ponto de vista do pipeline: basicamente a presença ou a ausência da aprovação humana. Por isso faz sentido começar pelo delivery, entender todas as etapas envolvidas e evoluir para o deployment quando o ambiente estiver maduro. O Continuous Deployment parece mais atraente porque elimina qualquer fricção entre o código aprovado e o ambiente de produção, no entanto ele exige uma maturidade grande do time e do processo. Para confiar em uma esteira 100% automatizada até produção, você precisa ter:

- Testes abrangentes e confiáveis.
- Verificações de segurança que realmente bloqueiem problemas.
- Monitoramento ativo do ambiente.
- Uma estratégia segura de reversão quando algo der errado.

Sem essa base, qualquer falha não detectada vai direto para o ambiente sem que ninguém tenha a chance de intervir.

Na prática, o Continuous Delivery é a abordagem mais adotada hoje. Começar por ele permite entender cada etapa do pipeline de entrega e, a partir daí, remover a aprovação humana quando o processo já estiver provado e o ambiente maduro o suficiente para suportar isso.