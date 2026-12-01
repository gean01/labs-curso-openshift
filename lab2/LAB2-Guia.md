# PUCPR – Escola Politécnica
Curso: Infraestrutura Cloud na Prática: Virtualização, SDN e Kubernetes  
Módulo 5.2: OpenShift  
Prof. Gean Ribeiro dos Santos


**LAB 2: Orquestração no Cluster OpenShift — Deploy de Containers Node.js e Roteamento de Rede no Sandbox**



Neste laboratório você sobe uma aplicação Node.js via Source-to-Image (S2I), observa Deployment e ReplicaSet (nomes e self-healing), publica com Service e Route, sobe a mesma app como StatefulSet (nomes previsíveis e DNS de Pod), testa resolução DNS entre projetos e explora um Pod com dois containers compartilhando rede e um volume persistente.

**Ambiente:** OpenShift Developer Sandbox. Duração estimada: até 1h30.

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

## Limpeza do Lab 1 (início)

Libere quota antes de começar. `oc delete all --all` não remove StatefulSet, PVC, Secret nem ConfigMap — por isso a sequência abaixo é mais completa. Os dados do PostgreSQL do Lab 1 serão apagados.

```bash
oc project <seu-projeto>-dev
oc delete all --all
oc delete statefulset,svc,secret,configmap,pvc,route -l app=lab-pg --ignore-not-found
oc delete all -l app=lab-app --ignore-not-found
oc delete route,svc,deploy,bc,is lab-app --ignore-not-found
oc delete pvc -l app=lab-pg --ignore-not-found
```

## Parte 1 — S2I, Deployment, ReplicaSet, Service e Route (~30 min)

A aplicação está em `lab2/app` (Express simples, sem banco). O S2I gera uma imagem no ImageStream `lab2-node`. Em seguida o Deployment referencia `lab2-node:latest`.

Caminho preferencial (código já no GitHub):

```bash
oc new-build nodejs~https://github.com/gean01/labs-curso-openshift.git --context-dir=lab2/app --name=lab2-node -l app=lab2-node,app.kubernetes.io/part-of=node-lab
oc logs -f bc/lab2-node
```

Alternativa sem push (build binário a partir da pasta local). Os comandos assumem que o terminal está em `labs-curso-openshift/lab2`:

```bash
oc new-build nodejs --name=lab2-node --binary=true -l app=lab2-node,app.kubernetes.io/part-of=node-lab
oc start-build lab2-node --from-dir=app --follow
```

Habilite a resolução local do ImageStream e inspecione o endereço no registry interno:

```bash
oc set image-lookup lab2-node
oc get is lab2-node
oc describe is lab2-node
oc get istag lab2-node:latest -o jsonpath='{.image.dockerImageReference}{"\n"}'
```

O valor impresso costuma começar com `image-registry.openshift-image-registry.svc:5000/<projeto>/lab2-node@sha256:...` — esse é o endereço interno da imagem gerada neste lab.

<mark>**Q1 (fácil):** Qual o endereço da imagem `lab2-node` no registry interno do cluster (cole a saída do `oc get istag`)?</mark>

Aplique Deployment, Service e Route:

```bash
oc apply -f 01-deployment.yaml
oc apply -f 02-service.yaml
oc apply -f 03-route.yaml
oc get pods -l app=lab2-node -w
```

(Interrompa o watch com Ctrl+C quando os dois Pods estiverem Running/Ready.)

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

Enquanto o Deployment existir, apagar Pod ou ReplicaSet não derruba a aplicação de forma permanente: o controller recompõe o estado desejado. Contraste: se a carga fosse só um manifesto `kind: Pod` (Parte 4), `oc delete pod` encerraria a aplicação até você reaplicar o YAML — não há ReplicaSet/Deployment para recriar.

<mark>**Q3 (média):** Quem recria o Pod quando você o apaga? Quem recria o ReplicaSet quando você o apaga?</mark>

<mark>**Q4 (fácil):** Por que um Deployment (e não um Pod solto) é adequado para manter a aplicação no ar após falhas?</mark>

Teste interno e pela Route (HTTPS edge):

```bash
oc exec deploy/lab2-node -- node -e "require('http').get('http://lab2-node-svc:8080/health', r => { let b=''; r.on('data', c => b += c); r.on('end', () => console.log(r.statusCode, b)); })"
HOST=$(oc get route lab2-node-route -o jsonpath='{.spec.host}')
curl -sS https://$HOST/
curl -sS https://$HOST/health
```

<mark>**Q5 (fácil):** Qual a diferença de papel entre o Service `lab2-node-svc` e a Route `lab2-node-route`?</mark>

## Parte 2 — Namespace e StatefulSet (nomes previsíveis) (~20 min)

Objetivo: subir a mesma aplicação como StatefulSet em outro namespace (`ns-para-statefulset`), com Pod de nome estável `lab2-ss-0` e Service headless para DNS `nomedopod.nomedoservico`.

```bash
oc new-project ns-para-statefulset
```

Nota Sandbox: se `oc new-project` retornar Forbidden (comum quando a conta só grava em `<usuario>-dev`), use o FALLBACK no final desta Parte: mantenha o StatefulSet no projeto padrão e ajuste o nome do namespace nos curls. O ideal didático continua sendo dois projetos distintos.

No namespace do StatefulSet, gere a imagem S2I com outro nome (`lab2-ss`) e aplique headless + StatefulSet. O build binário usa a pasta `app` dentro de `lab2`:

```bash
oc project ns-para-statefulset
oc new-build nodejs --name=lab2-ss --binary=true -l app=lab2-ss,app.kubernetes.io/part-of=node-lab
oc start-build lab2-ss --from-dir=app --follow
oc set image-lookup lab2-ss
oc get istag lab2-ss:latest -o jsonpath='{.image.dockerImageReference}{"\n"}'
oc apply -f 07-service-headless.yaml -n ns-para-statefulset
oc apply -f 08-statefulset.yaml -n ns-para-statefulset
oc get statefulset,pods -n ns-para-statefulset -l app=lab2-ss
```

O Pod se chama `lab2-ss-0` — ordinal previsível, sem hash de ReplicaSet. É esse nome estável que permite o DNS amigável começar com `nomedopod.nomedoservico`:

```bash
oc get pods -n ns-para-statefulset -l app=lab2-ss -o wide
```

Formas de DNS (headless + StatefulSet):

```text
lab2-ss-0.lab2-ss-svc.ns-para-statefulset.svc.cluster.local
lab2-ss-0.lab2-ss-svc.ns-para-statefulset
lab2-ss-0.lab2-ss-svc   # só resolve no MESMO namespace do cliente
```

<mark>**Q6 (média):** Por que o Pod do StatefulSet se chama `lab2-ss-0` (e não algo como `lab2-ss-7dcb768c67-x2f9p`)? Como isso se relaciona com o DNS `nomedopod.nomedoservico`?</mark>

<mark>**Q7 (fácil):** Para que serve o Service headless (`clusterIP: None`) junto ao StatefulSet?</mark>

FALLBACK Sandbox (sem segundo projeto):

```bash
oc project <seu-projeto>-dev
oc new-build nodejs --name=lab2-ss --binary=true -l app=lab2-ss,app.kubernetes.io/part-of=node-lab
oc start-build lab2-ss --from-dir=app --follow
oc set image-lookup lab2-ss
oc apply -f 07-service-headless.yaml -f 08-statefulset.yaml
```

Nesse fallback, `NS_SS=<seu-projeto>-dev` nos curls da Parte 3. O nome curto `lab2-ss-0.lab2-ss-svc` vai funcionar (mesmo namespace). Para ver falha de DNS por namespace errado, teste também um FQDN com namespace inventado (ex.: `ns-para-statefulset`) e registre o erro.

## Parte 3 — DNS a partir do Deployment (~15 min)

Volte ao projeto do Deployment. Defina `NS_SS=ns-para-statefulset` (caminho ideal) ou `NS_SS=<seu-projeto>-dev` (fallback). Execute os testes a partir de um Pod do `lab2-node`:

```bash
oc project <seu-projeto>-dev
NS_SS=ns-para-statefulset   # ou o projeto do fallback
```

O comando abaixo lê `NS_SS` de dentro do container (`process.env.NS_SS`). Ele só funciona se essa variável existir no ambiente do Pod:

```bash
oc exec deploy/lab2-node -- node -e "require('http').get('http://lab2-ss-0.lab2-ss-svc.'+process.env.NS_SS+'.svc.cluster.local:8080/health', r => { let b=''; r.on('data', c => b += c); r.on('end', () => console.log(r.statusCode, b)); }).on('error', e => console.error(e.message))"
```

Mais simples — o shell local expande `${NS_SS}` antes de enviar o comando ao Pod. Use três comandos separados:

```bash
oc exec deploy/lab2-node -- node -e "require('http').get('http://lab2-ss-0.lab2-ss-svc.${NS_SS}.svc.cluster.local:8080/health', r => r.pipe(process.stdout)).on('error', e => console.error(e.message))"
oc exec deploy/lab2-node -- node -e "require('http').get('http://lab2-ss-0.lab2-ss-svc.${NS_SS}:8080/health', r => r.pipe(process.stdout)).on('error', e => console.error(e.message))"
oc exec deploy/lab2-node -- node -e "require('http').get('http://lab2-ss-0.lab2-ss-svc:8080/health', r => r.pipe(process.stdout)).on('error', e => console.error(e.message))"
```

Esperado no caminho ideal (Deployment e StatefulSet em namespaces diferentes): os dois primeiros OK; o terceiro (nome curto sem namespace) falha. No fallback (mesmo namespace), o terceiro também OK — use então um `NS_SS` errado no FQDN para observar falha e explique no relatório.

<mark>**Q8 (média):** Por que `lab2-ss-0.lab2-ss-svc` (sem o nome do namespace) falha quando cliente e Service estão em projetos diferentes?</mark>

<mark>**Q9 (média):** O que muda, na resolução DNS, entre `...svc.cluster.local`, o nome com só o namespace, e o nome curto do Service?</mark>

## Parte 4 — Pod com dois containers e PVC (~25 min)

Aplique o PVC e o Pod multi-container no projeto padrão. Os dois containers compartilham a pilha de rede (`localhost`) e o volume `/dados`.

```bash
oc project <seu-projeto>-dev
oc apply -f 09-pvc.yaml
oc apply -f pod-com-2-containers.yaml
oc get pod pod-criado-com-oc-apply-node-python-http -w
```

(Interrompa o watch com Ctrl+C quando o Pod estiver Running.)

Rede compartilhada — curl de um container no outro via `127.0.0.1`:

```bash
oc exec pod-criado-com-oc-apply-node-python-http -c python-app -- python3 -c "import urllib.request; print(urllib.request.urlopen('http://127.0.0.1:8080/').read().decode())"
oc exec pod-criado-com-oc-apply-node-python-http -c node-app -- node -e "require('http').get('http://127.0.0.1:8081/', r => r.pipe(process.stdout))"
```

Grave um arquivo no volume a partir do Node e leia a partir do Python:

```bash
oc exec pod-criado-com-oc-apply-node-python-http -c node-app -- bash -c 'echo ola-lab2 > /dados/mensagem.txt && cat /dados/mensagem.txt'
oc exec pod-criado-com-oc-apply-node-python-http -c python-app -- cat /dados/mensagem.txt
```

Apague o Pod. Sem Deployment/ReplicaSet, a aplicação some. Reaplique o YAML: o Pod volta, e o arquivo em `/dados` permanece porque o PVC não foi apagado.

```bash
oc delete pod pod-criado-com-oc-apply-node-python-http
oc get pod pod-criado-com-oc-apply-node-python-http
oc apply -f pod-com-2-containers.yaml
oc wait --for=condition=Ready pod/pod-criado-com-oc-apply-node-python-http --timeout=180s
oc exec pod-criado-com-oc-apply-node-python-http -c node-app -- cat /dados/mensagem.txt
```

<mark>**Q10 (fácil):** Por que `127.0.0.1:8080` no container python alcança o processo Node do mesmo Pod?</mark>

<mark>**Q11 (média):** Por que, ao apagar este Pod, a aplicação não volta sozinha (diferente da Parte 1), mas o arquivo em `/dados` continua após o re-apply?</mark>

## Encerramento e limpeza (opcional)

```bash
oc project <seu-projeto>-dev
oc delete -f pod-com-2-containers.yaml --ignore-not-found
oc delete -f 09-pvc.yaml --ignore-not-found
oc delete all -l app=lab2-node --ignore-not-found
oc delete route lab2-node-route bc/lab2-node is/lab2-node --ignore-not-found
oc delete all -l app=lab2-ss --ignore-not-found
oc delete bc/lab2-ss is/lab2-ss --ignore-not-found
oc delete project ns-para-statefulset --ignore-not-found
```

## Lista das questões para o relatório

Inclua Q1 a Q11 (amarelo), com trechos de saída dos comandos quando fizer sentido.

## Arquivos do lab

- `lab2/app/` — código Node.js (S2I)
- `01-deployment.yaml` / `02-service.yaml` / `03-route.yaml` — Deployment `lab2-node`
- `07-service-headless.yaml` / `08-statefulset.yaml` — StatefulSet `lab2-ss`
- `09-pvc.yaml` / `pod-com-2-containers.yaml` — Pod multi-container + volume
- `04-deployment-git.yaml` — material extra (fora do roteiro oficial)
