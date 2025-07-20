Este documento define as regras de nomenclatura e boas práticas para branches, commits e pull requests (PR) no projeto **HybridSER*, visando manter a organização e facilitar a colaboração do time.

---

## 1. Nomenclatura de Branches

As branches devem seguir o padrão:

```
<tipo>/<descrição-curta>
```

### Tipos permitidos:

* `feature` — desenvolvimento de novas funcionalidades
* `fix` — correção de bugs
* `docs` — alterações na documentação
* `test` — criação ou ajustes em testes
* `chore` — tarefas de manutenção, setup ou configuração

### Exemplo:

* `feature/login-authentication`
* `fix/button-not-clickable`
* `docs/update-readme`
* `test/api-endpoint-tests`
* `chore/initial-setup`

---

## 2. Mensagens de Commit

As mensagens de commit devem ser claras e iniciadas com o tipo da mudança, no formato:

```
<tipo>: <descrição curta e objetiva>
```

### Tipos de commit:

* `feat` — nova funcionalidade
* `fix` — correção de bug
* `docs` — documentação
* `test` — testes
* `chore` — manutenção, configuração, etc.

### Exemplo:

```
feat: adicionar autenticação de usuário
fix: corrigir erro no botão de login
docs: atualizar README com instruções de setup
test: criar testes para endpoint de login
chore: setup inicial do projeto com README, setup.md e flake8
```

---

## 3. Pull Requests (PR)

* O título do PR deve ser claro e relacionado à tarefa.

* Pode usar o título da branch como base, mas prefira um título descritivo, ex:

  * "Initial project setup"
  * "Add user login feature"
  * "Fix button click bug"

* Após o merge do PR, **deletar a branch** para manter o repositório limpo.

---

## 4. Boas Práticas

* Utilize letras minúsculas e `-` para separar palavras nas branches.
* Mantenha as mensagens de commit objetivas e no modo imperativo (ex: "Add", "Fix", "Update").
* Faça commits pequenos e focados, para facilitar revisão e rollback.
* Sempre sincronize sua branch com a `main` antes de abrir o PR para evitar conflitos.
* Todos os comentários no código devem ser escritos em inglês.

---

## 5. Deletar Branches

Após o merge do PR, deletar a branch tanto no repositório remoto quanto local, para evitar acúmulo de branches antigas.

### Comandos para deletar:

* Deletar branch local:

  ```
  git branch -d nome-da-branch
  ```

* Deletar branch remota:

  ```
  git push origin --delete nome-da-branch
  ```
