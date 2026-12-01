# PUCPR – Escola Politécnica
Curso: Infraestrutura Cloud na Prática: Virtualização, SDN e Kubernetes  
Módulo 5.2: OpenShift  
Prof. Gean Ribeiro dos Santos


**LAB 2: Orquestração no Cluster OpenShift — Deploy de Containers Node.js e Roteamento de Rede no Sandbox**



Neste laboratório você sobe uma aplicação Node.js via Source-to-Image (S2I), observa Deployment e ReplicaSet (nomes e self-healing) e publica com Service e Route.

**Ambiente:** OpenShift Developer Sandbox. Duração estimada: cerca de 40 minutos.

Questões marcadas em <mark>AMARELO</mark> devem constar no seu relatório a ser entregue no prazo indicado pelo professor.

## Pré-requisitos

1. Conta no OpenShift Developer Sandbox e programa `oc` instalado no seu sistema operacional (Windows, Linux ou Mac).

2. Cópia do repositório do lab:

```bash
git clone https://github.com/gean01/labs-curso-openshift.git
cd labs-curso-openshift/lab2
```

Importante: caso não tenha o programa git para clonar o repositório (comando anterior falha), baixe e descompacte o zip em https://github.com/gean01/labs-curso-openshift/archive/refs/heads/main.zip e entre na pasta `lab2`.

3. Login no cluster

- Acesse https://sandbox.redhat.com/
- Na seção "OpenShift", clique em "Try it"
- Na tela que se abre, clique no canto superior direito em `<SEU_LOGIN>-dev` (exemplo: `gean-dev`)
- Clique em "Copy login command"
- Na tela que se abre, clique em "Display Token"
- Copie a linha abaixo de "Log in with this token". Ela se parece com este exemplo:

```bash
oc login --token=sha256~<SEU_TOKEN> --server=<ENDERECO_DO_SEU_CLUSTER>
```

- Cole o comando copiado no seu terminal

4. Confirme se o login deu certo e qual o projeto que está selecionado:

```bash
oc project
```

Saída esperada: `Using project "<LOGIN>-dev" on server "https://api.<dominio>.openshiftapps.com:6443".`

Anote o nome do seu projeto padrão (em geral `<usuario>-dev`). Nos comandos abaixo, use esse nome quando aparecer `<seu-projeto>-dev`.


## Parte 1 — S2I, Deployment, ReplicaSet, Service e Route (~40 min)

A aplicação está em `lab2/app` (Node simples, sem banco). O arquivo `00-build.yaml` declara o ImageStream `lab2-node` e o BuildConfig que faz o S2I (Source To Image). O cluster clona o repositório público (`contextDir: lab2/app`) e grava a imagem `lab2-node:latest`.  O Deployment (01-deployment) referencia esta imagem `lab2-node:latest`.

Criar o BuildConfig e ImageStream
```bash
oc apply -f 00-build.yaml
```

Ver logs do build
```bash
oc logs -f bc/lab2-node
```


(Interrompa o log com Ctrl+C quando o build terminar com sucesso.)

Ver o endereço no registry interno:
```bash
oc get is lab2-node
oc describe is lab2-node
oc get istag lab2-node:latest -o jsonpath='{.image.dockerImageReference}{"\n"}'
```

O valor começa com `image-registry.openshift-image-registry.svc:5000/<projeto>/lab2-node@sha256:...` — esse é o endereço interno da imagem gerada neste lab.

<mark>**Q1 (fácil):** Qual o endereço da imagem `lab2-node` no registry interno do cluster (cole a saída do `oc get istag`)?</mark>

Aplique Deployment, Service e Route:

```bash
oc apply -f 01-deployment.yaml
oc apply -f 02-service.yaml
oc apply -f 03-route.yaml
oc get pods -l app=lab2-node -w
```

(Interrompa o comando watch com Ctrl+C quando os dois Pods estiverem Running/Ready.)

Compare Deployment, ReplicaSet e Pods. O nome do Pod segue o padrão `<deployment>-<hash-do-rs>-<id-aleatório>`:

```bash
oc get deploy,rs,pods -l app=lab2-node
```

Anote o nome de um Pod e o nome do ReplicaSet. O segmento do meio do Pod é o hash do ReplicaSet. O Deployment cria o ReplicaSet; o ReplicaSet cria os Pods.

<mark>**Q2 (fácil):** Copie o nome de um Pod e o nome do ReplicaSet. Qual trecho do nome do Pod coincide com o ReplicaSet?</mark>

Self-healing — apague um Pod e observe o ReplicaSet recriar:

```bash
POD=$(oc get pods -l app=lab2-node -o jsonpath='{.items[0].metadata.name}')
echo $POD
oc delete pod $POD
oc get pods -l app=lab2-node -w
```

O hash do ReplicaSet permanece; só o sufixo aleatório do Pod muda.

Agora apague o ReplicaSet e observe o Deployment recriar o RS e os Pods:

```bash
RS=$(oc get rs -l app=lab2-node -o jsonpath='{.items[0].metadata.name}')
echo $RS
oc delete rs $RS
oc get deploy,rs,pods -l app=lab2-node -w
```

Enquanto o Deployment existir, apagar Pod ou ReplicaSet não derruba a aplicação de forma permanente: o controller recompõe o estado desejado. Contraste: se a carga fosse só um manifesto `kind: Pod`, `oc delete pod` encerraria a aplicação até você reaplicar o YAML — não há ReplicaSet nem Deployment para recriar.

<mark>**Q3:** Quem recria o Pod quando você o apaga? Quem recria o ReplicaSet quando você o apaga?</mark>

<mark>**Q4:** Por que um Deployment (e não um Pod solto) é melhor para manter a aplicação no ar após falhas?</mark>

Teste interno e pela Route (HTTPS edge):

```bash
oc exec deploy/lab2-node -- node -e "require('http').get('http://lab2-node-svc:8080/health', r => { let b=''; r.on('data', c => b += c); r.on('end', () => console.log(r.statusCode, b)); })"
HOST=$(oc get route lab2-node-route -o jsonpath='{.spec.host}')
curl -sS https://$HOST/
curl -sS https://$HOST/health
```


x
## Encerramento e limpeza (opcional)

```bash
oc project <seu-projeto>-dev
oc delete all -l app=lab2-node --ignore-not-found
oc delete route lab2-node-route bc/lab2-node is/lab2-node --ignore-not-found
```

## Lista das questões para o relatório

Inclua Q1 a Q5 (amarelo), com trechos de saída dos comandos quando fizer sentido.

## Arquivos do lab

- `lab2/app/` — código Node.js (S2I)
- `00-build.yaml` — ImageStream e BuildConfig `lab2-node`
- `01-deployment.yaml` / `02-service.yaml` / `03-route.yaml` — Deployment, Service e Route `lab2-node`
- `arquitetura-lab2.svg` / `arquitetura-lab2.png` — diagrama do roteiro oficial
- `04-deployment-git.yaml` — opcional, fora do roteiro oficial
