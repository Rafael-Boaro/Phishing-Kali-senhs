# Simulação de Engenharia Social e Phishing em Ambiente de Testes

Documentação de laboratório prático de segurança ofensiva simulando captura de credenciais (*credential harvesting*) com o Social-Engineer Toolkit (SEToolkit) no Kali Linux, com foco em conscientização e controles defensivos.

> **Escopo do repositório:** Este repositório é exclusivamente documental e contém evidências de laboratório (`README.md`, `assets/senha1.png` e `assets/senha2.png`), sem código executável.

> **AVISO LEGAL E ÉTICA PROFISSIONAL:**  
> Este laboratório foi executado estritamente em ambiente controlado e isolado (rede local de testes) com credenciais fictícias, para fins educacionais no curso de Cibersegurança da DIO. O uso não autorizado dessas técnicas contra pessoas, redes ou sistemas de terceiros é crime.

## Contexto e Problema

A engenharia social permanece entre os principais vetores de comprometimento de credenciais em organizações. Sem visualizar na prática como uma página de login clonada intercepta dados submetidos via POST em texto claro, usuários subestimam o risco de links enganosos e equipes subestimam a importância da autenticação multifator resistente a phishing.

## Solução Proposta (Fluxo do Laboratório)

```text
Kali Linux (ambiente isolado)
  -> SEToolkit -> Website Attack Vectors -> Credential Harvester -> Site Cloner
  -> Cliente de teste acessa IP local e envia credenciais fictícias
  -> Listener intercepta campos POST (usuário e senha) no terminal
```

## Ferramentas e Ambiente de Laboratório

| Componente | Especificação |
|---|---|
| Sistema Operacional | Kali Linux (rede local isolada `192.168.x.x`) |
| Framework utilizado | Social-Engineer Toolkit (SEToolkit) |
| Vetor de simulação | Web Site Attack Vectors |
| Método de captura | Credential Harvester Attack Method (Site Cloner) |
| Alvo da simulação | Página de login clonada em ambiente isolado com dados fictícios |

## Execução da Simulação (Referência em Laboratório Isolado)

1. Iniciar o SEToolkit com privilégios elevados no Kali Linux:

```bash
sudo setoolkit
```

2. Navegar pelos menus:
   - Opção 1: `Social-Engineering Attacks`
   - Opção 2: `Website Attack Vectors`
   - Opção 3: `Credential Harvester Attack Method`
   - Opção 4: `Site Cloner`

3. Definir o endereço IP local do Kali Linux para o listener e a URL de teste a ser clonada.

## Evidências da Simulação (Credenciais Fictícias)

Ao submeter dados de teste na página clonada em rede local, o listener do SEToolkit exibe os campos da requisição POST em texto claro no terminal:

### Captura de teste 1

![Primeira evidência de captura com dados fictícios](assets/senha1.png)

### Captura de teste 2

![Segunda evidência de captura com dados fictícios](assets/senha2.png)

## Medidas de Defesa e Mitigação

1. **Autenticação Multifator resistente a phishing (FIDO2 / WebAuthn / Passkeys):** vincula criptograficamente a autenticação ao domínio legítimo, impedindo o uso da credencial capturada por um proxy ou clone.
2. **Gerenciadores de senha:** vinculam credenciais ao domínio oficial e recusam o autopreenchimento em domínios falsificados ou endereços IP.
3. **Filtros antiphishing e DNS seguro:** gateways de e-mail e resolvedores DNS com bloqueio de domínios recém-registrados ou maliciosos.
4. **Conscientização contínua e inspeção de URL/TLS:** verificação do domínio exato antes de inserir dados de acesso.

## Resultados e Limitações Conhecidas

- **Resultados verificados:** demonstração bem-sucedida da interceptação de campos POST em ambiente local isolado com credenciais fictícias (`assets/senha1.png` e `assets/senha2.png`).
- **Limitações conhecidas:**
  - Repositório estritamente documental (sem scripts próprios ou automação de laboratório em container/Vagrant).
  - O método `Site Cloner` básico não reproduz mecanismos modernos de proteção (como HSTS estrito, CSP e MFA FIDO2), servindo exclusivamente como demonstração didática do vetor clássico de credential harvesting.
