# Comandos Linux

Arquivo de consulta rápida com comandos Linux aprendidos durante os laboratórios do TryHackMe.

---

## Navegação entre diretórios

### `pwd`

**Função:** Exibe o caminho (path) atual da pasta em que você está.

**Exemplo:**
```bash
pwd
```

### `cd`

**Função:** Serve para mudar de pasta/diretório.

**Exemplo:**
```bash
cd Documents
```

Para voltar um diretório:
```bash
cd ..
```

---

## Listagem de arquivos e diretórios

### `ls`

**Função:** Ler/exibir todos os arquivos da pasta atual.

**Exemplo:**
```bash
ls
```

---

## Leitura de arquivos

### `cat`

**Função:** Serve para ler ou exibir o conteúdo do arquivo de texto diretamente no terminal.

**Exemplo:**
```bash
cat note.txt
```

---

## Procurar arquivos

### `find`

**Funcao:** Serve para pocurar arquivos

**Exemplo:**
```bash
find ~ -name "arquivo.txt"
```

- ~ — inicia a busca no diretório pessoal.
 
- -name — procura pelo nome exato informado.

## Informações do usuário e sistema

### `whoami`

**Função:** Exibir o nome do usuário atualmente conectado.

**Exemplo:**
```bash
whoami
```

### `uname`

**Função:** Exibir o nome do kernel do sistema operacional.

**Exemplo:**
```bash
uname
```

### `uname -a`

**Função:** Exibir todas as informações disponíveis sobre o sistema, incluindo versão do kernel e arquitetura.

**Exemplo:**
```bash
uname -a
```

**Parâmetros:**
- `-a`: exibe todas as informações disponíveis.

---

## Informações de armazenamento

### `df -h`

**Função:** Exibir o espaço disponível e utilizado nos sistemas de arquivos.

**Exemplo:**
```bash
df -h
```

**Parâmetros:**
- `df`: exibe informações sobre o espaço em disco.
- `-h`: apresenta os valores em formato legível (KB, MB, GB).

---

## Diretórios importantes do Linux

### `/etc`

**Função:** Diretório que armazena arquivos de configuração do sistema e de serviços.

**Exemplos:**
```bash
/etc/passwd
/etc/hostname
/etc/hosts
```

- `/etc/passwd`: contém informações sobre as contas de usuários.
- `/etc/hostname`: armazena o nome da máquina.
- `/etc/hosts`: permite associar nomes de host a endereços IP.

---


## Resumo rápido

| Comando | Função |
|---|---|
| `pwd` | Exibir o diretório atual |
| `cd` | Navegar entre diretórios |
| `cd ..` | Voltar um diretório |
| `ls` | Listar arquivos e diretórios |
| `cat` | Exibir conteúdo de arquivos |
| `find` | Procurar arquivos e diretórios |
| `whoami` | Exibir o usuário atual |
| `uname` | Exibir o nome do kernel |
| `uname -a` | Exibir informações completas do sistema |
| `df -h` | Exibir espaço em disco em formato legível |