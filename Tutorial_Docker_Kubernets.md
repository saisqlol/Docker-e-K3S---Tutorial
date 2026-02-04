### **TUTORIAL: Implantando um Novo Script Python Agendado no Kubernetes (K3s)**

Este guia é um passo a passo para containerizar e agendar a execução de um novo script Python no seu ambiente já configurado com Docker e K3s na VM Linux.

**Pré-requisitos:**

  * Acesso SSH à sua VM.
  * Docker e K3s já instalados na VM.
  * Seu novo script Python e arquivos de dependência (como `chave.json`) prontos.

-----

### **Passo 1: Preparar o Ambiente do Novo Script**

Para cada novo script, crie um diretório de trabalho isolado. Isso mantém seus projetos organizados.

1.  **Conecte-se à sua VM** via SSH.

2.  **Crie um novo diretório** para o seu script e entre nele. Substitua `<nome-do-novo-script>` pelo nome do seu projeto (ex: `senior-notas-fiscais`).

    ```bash
    mkdir <nome-do-novo-script>
    cd <nome-do-novo-script>
    ```

3.  **Coloque os arquivos necessários** dentro deste novo diretório:

      * O seu script principal (ex: `notas_fiscais.py`).
      * O arquivo `requirements.txt` com as bibliotecas Python necessárias.
      * Qualquer outro arquivo que o script utilize, como `chave.json`.

    **⚠️ Importante:** Verifique se o caminho para arquivos como a `chave.json` *dentro do seu script Python* está relativo (ex: `os.environ['GOOGLE_APPLICATION_CREDENTIALS'] = r'chave.json'`), pois ele será executado de dentro da mesma pasta no contêiner.

-----

### **Passo 2: Criar o `Dockerfile` para o Novo Script**

O `Dockerfile` é a receita para construir a imagem do contêiner.

1.  **Dentro do diretório do seu novo script**, crie um arquivo chamado `Dockerfile` com o seguinte conteúdo:

    ```dockerfile
    # Use uma imagem base oficial e leve do Python
    FROM python:3.9-slim

    # Defina o diretório de trabalho dentro do contêiner
    WORKDIR /app

    # Copie os arquivos de requisitos e dependências primeiro
    COPY requirements.txt .
    # Se usar uma chave ou outro arquivo, copie-o também
    COPY chave.json .

    # Instale as dependências do Python
    RUN pip install --no-cache-dir -r requirements.txt

    # Copie o restante do código da sua aplicação
    COPY . .

    # Defina o comando para executar seu script quando o contêiner iniciar
    # ATENÇÃO: Troque "meu_script.py" pelo nome do seu arquivo .py
    CMD ["python", "meu_script.py"]
    ```

-----

### **Passo 3: Construir a Imagem e Importar para o Kubernetes**

Este é o passo crucial onde você cria a imagem do Docker e a torna visível para o K3s, evitando o erro `ErrImagePull`.

1.  **Ainda no diretório do seu script**, execute os três comandos abaixo em sequência. Substitua `<nome-da-imagem>` por um nome único para sua imagem (ex: `senior-notas-fiscais-job`).

    ```bash
    # 1. Construa a imagem Docker
    sudo docker build -t <nome-da-imagem>:1.0 .

    # 1.1 Teste sua imagem Docker
    docker run --rm <nome-da-sua-imagem>

    # 2. Salve a imagem recém-criada em um arquivo .tar
    sudo docker save -o <nome-da-imagem>.tar <nome-da-imagem>:1.0

    # 3. Importe o arquivo .tar para o armazenamento interno de imagens do K3s
    sudo k3s ctr images import <nome-da-imagem>.tar
    ```

-----

### **Passo 4: Criar o Arquivo de Agendamento (`CronJob`)**

Este arquivo YAML diz ao Kubernetes quando e como executar seu script.

1.  **No mesmo diretório**, crie um arquivo de manifesto. O nome pode ser `cronjob-<nome-do-novo-script>.yaml`.

2.  **Cole o template abaixo** e **edite as 3 seções marcadas**:

    ```yaml
    apiVersion: batch/v1
    kind: CronJob
    metadata:
      # ---> 1. EDITE AQUI: Dê um nome único para o seu job no Kubernetes
      name: job-<nome-do-novo-script>
    spec:
      # ---> 2. EDITE AQUI: Defina a frequência de execução no formato Cron
      #      Exemplos:
      #      "0 */2 * * *"  = A cada 2 horas
      #      "30 8 * * 1-5" = Às 8:30 da manhã, de segunda a sexta
      #      (Use https://crontab.guru/ para ajuda)
      schedule: "<frequencia_cron>"
      jobTemplate:
        spec:
          template:
            spec:
              containers:
              - name: container-<nome-do-novo-script>
                # ---> 3. EDITE AQUI: Use o mesmo nome e tag da imagem que você construiu no Passo 3
                image: <nome-da-imagem>:1.0
                imagePullPolicy: IfNotPresent
              restartPolicy: OnFailure
    ```

-----

### **Passo 5: Implantar, Testar e Monitorar**

O último passo é aplicar a configuração e verificar se tudo funciona.

1.  **Aplique o arquivo `CronJob`** ao cluster Kubernetes:

    ```bash
    sudo kubectl apply -f cronjob-<nome-do-novo-script>.yaml
    ```

2.  **Para testar a execução imediatamente** (sem esperar o agendamento):

    ```bash
    # Use o mesmo nome que você deu ao job na seção "metadata" do YAML
    sudo kubectl create job --from=cronjob/job-<nome-do-novo-script> teste-manual-agora
    ```

3.  **Comandos para monitoramento:**

      * **Ver todos os agendamentos ativos:**
        ```bash
        sudo kubectl get cronjobs
        ```
      * **Ver os contêineres em execução ou que já terminaram (os "Pods"):**
        ```bash
        sudo kubectl get pods
        ```
        Procure por um pod com o nome do seu job. O status deve passar por `ContainerCreating` -\> `Running` -\> `Completed`. Se aparecer `Error` ou `ErrImagePull`, algo deu errado.
      * **Ver os logs (a saída `print`) do seu script:**
        ```bash
        # Primeiro, pegue o nome do pod com "kubectl get pods"
        sudo kubectl logs <nome-completo-do-pod>
        ```

Seguindo esses 5 passos, você poderá implantar quantos scripts agendados precisar de forma padronizada e robusta.

# Guia Completo: Como Atualizar uma Aplicação Agendada (CronJob) no K3s

Este guia detalha o processo à prova de falhas para atualizar uma imagem Docker que já está em uso por um `CronJob` no K3s. Seguir estes passos garante que o cache de imagens antigas seja limpo e que a nova versão do seu script seja executada corretamente.

O processo é dividido em três etapas principais:
1.  **Limpeza Completa:** Remover o CronJob e todas as imagens antigas do K3s e do Docker local.
2.  **Reconstrução:** Criar a nova imagem de forma limpa e otimizada.
3.  **Re-implantação e Verificação:** Subir o novo CronJob e verificar se a nova versão está rodando.

---

## Parte 1: Limpeza Completa do Ambiente 🧹

Antes de construir a nova imagem, precisamos garantir que não há nenhum resquício da versão antiga no cluster ou na sua máquina.

### 1.1. Deletar o CronJob e Jobs Antigos no K3s

Primeiro, removemos o agendador (`CronJob`) para impedir que ele tente executar a imagem enquanto a removemos.

```bash
# 1. Encontre o nome exato do seu CronJob
kubectl get cronjob

# 2. Delete o CronJob encontrado (substitua pelo seu nome)
kubectl delete cronjob <NOME_DO_SEU_CRONJOB>

# 3. Liste os jobs antigos criados por ele
kubectl get jobs

# 4. Delete os jobs antigos (substitua pelos nomes corretos)
kubectl delete job <NOME_DO_JOB_1> <NOME_DO_JOB_2>
```

### 1.2. Deletar a Imagem do Cache do K3s

Agora, removemos a imagem do armazenamento interno do K3s (`containerd`).

```bash
# 1. Liste as imagens no K3s para encontrar o nome completo (geralmente começa com 'docker.io/library/...')
sudo k3s ctr images ls | grep <NOME_DA_SUA_IMAGEM>

# 2. Delete a imagem usando o nome completo que você encontrou
sudo k3s ctr images rm <NOME_COMPLETO_DA_IMAGEM:TAG>
```

### 1.3. Deletar a Imagem do Docker Local

Finalmente, limpamos a imagem da sua máquina de desenvolvimento.

```bash
# 1. Delete a imagem pelo nome e tag
docker rmi <NOME_DA_SUA_IMAGEM>:latest

# 2. (Recomendado) Limpe quaisquer imagens órfãs (<none>) que possam ter sobrado
docker image prune
```

> **Verificação:** Neste ponto, seu ambiente está limpo. Os comandos `kubectl get cronjob` e `sudo k3s ctr images ls | grep ...` não devem retornar nada relacionado à sua aplicação.

---

## Parte 2: Reconstruindo a Imagem Corretamente

Com o ambiente limpo, vamos reconstruir a imagem seguindo as melhores práticas.

### 2.1. Crie um arquivo `.dockerignore`

Para evitar que a imagem cresça de tamanho a cada build, crie um arquivo chamado `.dockerignore` no mesmo diretório do seu `Dockerfile` com o seguinte conteúdo:

```
# Arquivos do Docker e Git
Dockerfile
.dockerignore
.git
.gitignore

# Arquivos de exportação de imagem que vamos criar
*.tar

# Ambiente virtual do Python (se usar)
.venv
env/
venv/

# Arquivos de cache do Python
__pycache__/
*.pyc
```

### 2.2. Construa a Nova Imagem

Agora, construa a imagem. O Docker vai usar o `.dockerignore` para não incluir arquivos desnecessários.

```bash
# Substitua <NOME_DA_SUA_IMAGEM> pelo nome que você usa
docker build -t <NOME_DA_SUA_IMAGEM> .
```

---

## Parte 3: Re-implantando e Verificando a Aplicação

Com a nova imagem pronta, vamos enviá-la para o K3s e reativar o CronJob.

### 3.1. Importe a Nova Imagem para o K3s

Usamos o método `save`/`import` para transferir a imagem.

```bash
# 1. Salve a imagem recém-criada em um arquivo .tar
docker save -o imagem.tar <NOME_DA_SUA_IMAGEM>:latest

# 2. Importe o arquivo .tar para o K3s
sudo k3s ctr image import imagem.tar

# 3. (Importante) Delete o arquivo .tar para manter o diretório limpo
rm imagem.tar
```

### 3.2. Aplique o YAML do CronJob Novamente

Agora que a nova imagem está no K3s, podemos recriar o CronJob.

```bash
# Substitua 'seu-cronjob.yaml' pelo nome do seu arquivo de configuração
kubectl apply -f seu-cronjob.yaml
```

### 3.3. (Bônus) Verificação Imediata

Para ter certeza de que a nova versão está funcionando sem ter que esperar o próximo `schedule`, você pode forçar uma execução manual.

```bash
# 1. Crie um Job manualmente a partir do seu CronJob (o nome 'teste-manual-1' é só um exemplo)
kubectl create job --from=cronjob/<NOME_DO_SEU_CRONJOB> teste-manual-1

# 2. Aguarde o Pod ser criado e finalizar. Monitore com o comando:
watch kubectl get pods

# 3. Quando o status for 'Completed', verifique os logs para confirmar as alterações
POD_NAME=$(kubectl get pods --selector=job-name=teste-manual-1 -o jsonpath="{.items[0].metadata.name}")
kubectl logs $POD_NAME
```

Se os logs mostrarem as saídas esperadas do seu script modificado, o processo foi um sucesso!
