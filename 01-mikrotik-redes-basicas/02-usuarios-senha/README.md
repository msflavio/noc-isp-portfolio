# 02 — MikroTik CHR: Senha do Admin e Criação de Usuário

Definição de senha para o usuário padrão `admin` e criação de um usuário nominal com grupo de acesso, no **MikroTik CHR** pelo **Winbox**.

## Ambiente

| Item | Valor |
|---|---|
| Virtualização | VMware Workstation + EVE-NG |
| Roteador | MikroTik CHR — RouterOS 6.48.6 |
| Acesso | Winbox — `192.168.145.200` |

## Passo a passo

### 1. Senha do usuário `admin`

Por padrão, o RouterOS vem com o usuário `admin` sem senha. A senha foi definida em **System > Users > admin > Password**.

![Senha do admin](01-senha-admin.png)

### 2. Grupos de acesso

O RouterOS traz três grupos padrão, cada um com um conjunto de políticas:

| Grupo | Permissão |
|---|---|
| `full` | Acesso total, incluindo gerenciar usuários e políticas |
| `write` | Altera configurações, mas não gerencia usuários e políticas |
| `read` | Apenas visualização, sem alterar configurações |

![Grupos padrão](02-grupos-padrao.png)

### 3. Criação de usuário

Novo usuário `Flavio`, no grupo `full`, com senha própria.

![Novo usuário](03-novo-usuario.png)

### 4. Validação

Lista de usuários com o `admin` e o novo usuário `Flavio`.

![Lista de usuários](04-lista-usuarios.png)

## Comandos equivalentes (CLI)

```
/user set admin password=<senha>
/user group print
/user add name=Flavio group=full password=<senha>
/user print
```

## Aprendizados

- O usuário `admin` sem senha é o primeiro ponto a corrigir em qualquer equipamento novo.
- Cada pessoa deve ter seu próprio usuário, o que permite rastrear quem fez cada alteração nos logs.
- O grupo define o nível de acesso: `full` para administradores, `write` para operação e `read` para monitoramento.
