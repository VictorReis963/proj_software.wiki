 
# identificação caso 1

## 1.candidatos a classes

Lista dos substantivos encontrados:

* candidato
* email
* CPF / CNPJ
* sistema
* cadastro
* formulário
* identificação
* nome
* sexo
* data de nascimento
* nacionalidade
* endereço residencial
* endereço comercial
* profissão
* dados
* perfil
* habilidades
* interesses
* termo de compromisso
* diretrizes
* situação
* validação
* link de validação
* prazo
* e-mail
* certidões negativas
* probidade administrativa
* inelegibilidade
* representante legal
* informação
* base de candidatos
* suporte
* mensagem

## 2.candidatos a classes

* Candidato
* Email
* CPF
* CNPJ
* Sistema
* Formulario
* Identificacao
* Endereco
* Perfil
* Habilidades
* Interesses
* TermoCompromisso
* SituacaoAfiliação
* ValidacaoEmail
* LinkValidacao
* CertidaoNegativa
* RepresentanteLegal
* Suporte (avaliar relevância)
* Mensagem (avaliar p/ UI)


## 3.Lista Final de Classes do Caso 1

1. **Candidato**
2. **DocumentoIdentificacao**
3. **Endereco**
4. **PerfilVoluntario**
5. **TermoCompromisso**
6. **SituacaoAfiliação**
7. **ValidacaoEmail**
8. **LinkValidacao**
9. **CertidaoNegativa**
10. **RepresentanteLegal**


## 4. Associações entre as classes

* **Candidato —possui→ DocumentoIdentificacao**
* **Candidato —possui→ Endereco**
* **Candidato —possui→ PerfilVoluntario**
* **Candidato —aceita→ TermoCompromisso**
* **Candidato —tem→ SituacaoAfiliação**
* **Candidato —recebe→ ValidacaoEmail**
* **ValidacaoEmail —contém→ LinkValidacao**
* **Candidato —anexa→ CertidaoNegativa** (somente PJ)
* **Candidato —é representado por→ RepresentanteLegal** (somente PJ)

## 5. Atributos relevantes (por classe)

### Candidato

* nome
* email
* documentoIdentificacao
* enderecos (lista ou 2 campos)
* dataNascimento
* nacionalidade
* profissao
* perfilVoluntario
* termoCompromissoAceito (boolean)
* situacaoAfiliação

### DocumentoIdentificacao

* tipo (CPF/CNPJ)
* numero

### Endereco

* rua
* numero
* bairro
* cidade
* uf
* cep

### Perfil Voluntario

* lista_Habilidades
* lista_Interesses

### Termo_Compromisso

* data_Aceite
* versao

### Situacao_Afiliação

* estado (string)
* data_Atualizacao

### Validacao_Email

* email
* link_Validacao
* status (validado / pendente / expirado)

### Link_Validacao

* token
* data_Criacao
* data_Expiracao

### Certidao_Negativa

* tipo
* arquivo_Anexado

### Representante_Legal

* nome
* email
* documentoIdentificacao

---

## 6. Cardinalidades

* **Candidato 1 — 1 DocumentoIdentificacao**
* **Candidato 1 — 2 Endereco** (residencial, comercial)
* **Candidato 1 — 1 PerfilVoluntario**
* **Candidato 1 — 1 SituacaoAfiliação**
* **Candidato 1 — 1 ValidacaoEmail**
* **ValidacaoEmail 1 — 1 LinkValidacao**
* **Candidato 1 — 0..N CertidaoNegativa**
* **Candidato 1 — 0..1 RepresentanteLegal**

---

## 7. Agregações / Composições

### Composição

* **Candidato — DocumentoIdentificacao** (não existe sem o candidato)
* **Candidato — PerfilVoluntario**
* **ValidacaoEmail — LinkValidacao**

### Agregação

* **Candidato — Endereco**
  (endereços podem existir como objetos independentes)

# Identificação caso 2 (Representante/ aceita afiliação)

## **1. Candidatos a classes**

Lista de substantivos encontrados na descrição do projeto:

* representante da Rede Mais Social
* sessão de uso
* candidatos
* voluntários
* aprovação
* relação de candidatos
* informações detalhadas
* perfil
* habilidades
* interesses
* ONG parceira
* campanhas
* recomendação
* login
* senha
* e-mail
* instruções
* motivo da rejeição
* mensagem
* base de candidatos


## **2. Lista de substantivos (candidatos a classes)**

* RepresentanteRMS
* Sessao
* Candidato
* Voluntario
* RelacaoCandidatos
* Perfil
* Habilidades
* Interesses
* ONG
* Campanha
* Recomendacao
* Login
* Senha
* Email
* MotivoRejeicao
* Mensagem


## 3.**Lista de Final de Classes do Caso 2 **

1. **RepresentanteRMS**
2. **Candidato** (reutilizada do Caso 1)
3. **PerfilVoluntario** (reutilizada do Caso 1)
4. **ONG**
5. **Campanha**
6. **Recomendacao**
7. **MotivoRejeicao**
8. **CredenciaisAcesso**



## **4. Associações entre as classes**

* **RepresentanteRMS —avalia→ Candidato**
* **Candidato —possui→ PerfilVoluntario**
* **RepresentanteRMS —recomenda→ ONG**
* **ONG —oferece→ Campanha**
* **Candidato —recebe→ Recomendacao**
* **Recomendacao —inclui→ ONG**
* **Recomendacao —inclui→ Campanha**
* **Candidato —recebe→ CredenciaisAcesso**
* **Candidato —tem→ MotivoRejeicao** (se reprovado)


## 5. Atributos relevantes (por classe)**

### **RepresentanteRMS**

* id
* nome
* email
* cargo

### **Candidato**

(Mesma do caso 1, com acréscimos relevantes aqui:)

* situacaoAfiliação (aprovado / rejeitado / pendente)

### **PerfilVoluntario**

* habilidades
* interesses

### **ONG**

* id
* nome
* descricao
* areaAtuacao

### **Campanha**

* id
* nome
* descricao
* dataInicio
* dataFim

### **Recomendacao**

* candidato
* ong
* campanhas (lista)
* dataRecomendacao

### **MotivoRejeicao**

* descricao
* dataRegistro

### **CredenciaisAcesso**

* login
* senha
* dataGeracao

# **6. Cardinalidades**

* **RepresentanteRMS 1 — N Candidato**
* **Candidato 1 — 1 PerfilVoluntario**
* **Candidato 1 — 0..1 Recomendacao**
* **Recomendacao 1 — N Campanha**
* **Recomendacao 1 — 1 ONG**
* **ONG 1 — N Campanha**
* **Candidato 1 — 0..1 CredenciaisAcesso**
* **Candidato 1 — 0..1 MotivoRejeicao**

##7. **Agregação / Composição**

###  Composição

* **Recomendacao — Campanha** (a recomendação não existe sem as campanhas recomendadas)
* **Recomendacao — ONG**

###  Agregação

* **Candidato — CredenciaisAcesso**
* **Candidato — MotivoRejeicao**

