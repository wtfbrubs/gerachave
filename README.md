# gerachave

Script Bash para geração de chaves SSH RSA 4096-bit nos formatos PEM, PUB e PPK (PuTTY).

## Pré-requisitos

| Dependência | Pacote | Obrigatório |
|---|---|---|
| `ssh-keygen` | `openssh-client` | Sim |
| `puttygen` | `putty-tools` | Não (PPK opcional) |

Para instalar as dependências no Debian/Ubuntu:

```bash
sudo apt install openssh-client putty-tools
```

## Instalação

```bash
git clone git@github.com:wtfbrubs/gerachave.git
cd gerachave
chmod +x gerachave
sudo cp gerachave /usr/local/bin/gerachave
```

Ou sem instalar globalmente, execute diretamente do diretório clonado.

## Uso

```bash
gerachave <nome_da_chave>
```

### Exemplos

```bash
gerachave minha-chave
gerachave servidor-producao
gerachave deploy-aws
```

## Arquivos gerados

Após a execução, os seguintes arquivos são criados no diretório atual:

| Arquivo | Descrição |
|---|---|
| `<nome>.pem` | Chave privada RSA no formato PEM (permissão `600`) |
| `<nome>.pub` | Chave pública no formato OpenSSH |
| `<nome>.ppk` | Chave privada no formato PuTTY (gerado apenas se `puttygen` estiver instalado) |

O comentário embutido na chave segue o padrão `<nome>@DD-MM-YYYY`.

## Exemplo de saída

```
Gerando chave RSA 4096-bit...
Generating public/private rsa key pair.
Your identification has been saved in deploy-aws.pem
Your public key has been saved in deploy-aws.pub
The key fingerprint is:
SHA256:xXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxXxX deploy-aws@28-04-2026
Chave pública:
ssh-rsa AAAA...
Convertendo PEM para PPK...

Chaves geradas com sucesso:
  PEM (privada): deploy-aws.pem
  PPK (PuTTY):   deploy-aws.ppk
  PUB (pública): deploy-aws.pub
```

## Comportamento

- O script **não sobrescreve** arquivos existentes. Se `<nome>.pem` ou `<nome>.pub` já existirem, a execução é abortada.
- A chave privada é gerada **sem passphrase**.
- A conversão para PPK é silenciosamente ignorada caso `puttygen` não esteja instalado.

## Licença

MIT
