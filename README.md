# [ MIGRAR ] — PRD v0.1 (Rascunho)

> **Status:** Em elaboração | **Versão:** 0.1 | **Data:** 30/03/2026

---

## 1. Resumo do Projeto

**[ NOME ]** é um assistente conversacional com inteligência artificial voltado para pessoas que desejam adotar ou aprimorar hábitos alimentares saudáveis. Por meio de uma interface de chat intuitiva, o aplicativo permite que os usuários registrem suas refeições diárias, acompanhem a ingestão de calorias e macronutrientes, descubram novas receitas e acessem conteúdos sobre saúde e nutrição, tudo em um único lugar, sem exigir conhecimentos técnicos prévios em nutrição.

---

## 2. O Problema / A Demanda

A crescente popularização da cultura fitness e da alimentação saudável, impulsionada principalmente pelas redes sociais, tem gerado uma demanda real por ferramentas acessíveis e personalizadas de acompanhamento nutricional. No entanto, a maioria das soluções disponíveis no mercado apresenta interfaces complexas, exige inserção manual extensiva de dados ou limita-se a simples contadores de calorias sem contexto educativo.

O resultado é um público motivado, mas sem suporte adequado: pessoas que iniciam dietas sem entender o papel dos macronutrientes, atletas que não conseguem ajustar sua alimentação às suas metas, e iniciantes que abandonam o processo por falta de orientação prática e acessível.

---

## 3. A Solução

**[ NOME ]** oferece uma experiência conversacional com IA para guiar o usuário em sua jornada alimentar. A solução se diferencia por combinar:

- **Registro inteligente de refeições** via chat em linguagem natural, sem formulários complexos;
- **Contagem e análise de calorias e macronutrientes** (proteínas, carboidratos e gorduras) de forma automatizada;
- **Sugestão de receitas** como alternativas acessíveis ao que o usuário já consome;
- **Conteúdos educativos sobre saúde e alimentação** integrados à conversa, entregues no momento certo;
- **Acompanhamento de progresso** ao longo do tempo, com histórico de refeições e evolução de metas.

O foco é ser um apoio acessível, motivador e informativo na jornada de quem deseja comer melhor.

---

## 4. Usuários-Alvo

| Perfil | Descrição | Principal necessidade |
|---|---|---|
| **Atletas e praticantes de esportes** | Pessoas com rotina de treinos que precisam controlar rigorosamente a dieta para desempenho ou composição corporal | Precisão no acompanhamento de macros e calorias |
| **Pessoas em processo de emagrecimento** | Indivíduos com meta de perda de peso que buscam criar um déficit calórico de forma consciente e sustentável | Entender o que consomem sem julgamento |
| **Pessoas em mudança de hábitos** | Público geral que deseja transitar para uma alimentação mais equilibrada, mas sem experiência com dietas | Orientação acessível e descoberta de novas opções alimentares |

---

## 5. Requisitos Funcionais

### 5.1 Autenticação e Perfil

| Código | Requisito | Prioridade |
|---|---|---|
| RF01 | O sistema deve permitir cadastro e login via e-mail e senha | Alta |
| RF02 | O usuário deve poder configurar seu perfil com: nome, idade, sexo biológico, peso, altura, nível de atividade física e objetivo (emagrecer, manter, ganhar massa) | Alta |
| RF03 | O sistema deve calcular automaticamente a Taxa Metabólica Basal (TMB) e a necessidade calórica diária com base nos dados do perfil | Alta |

### 5.2 Registro de Refeições

| Código | Requisito | Prioridade |
|---|---|---|
| RF04 | O usuário deve poder registrar refeições em linguagem natural via chat (ex.: "comi uma xícara de arroz com frango grelhado") | Alta |
| RF05 | A IA deve identificar os alimentos mencionados, estimar as quantidades e retornar os valores nutricionais correspondentes | Alta |
| RF06 | O sistema deve categorizar as refeições por tipo (café da manhã, almoço, jantar, lanches) | Média |
| RF07 | O usuário deve poder confirmar, editar ou rejeitar os dados nutricionais sugeridos pela IA | Alta |

### 5.3 Acompanhamento Nutricional

| Código | Requisito | Prioridade |
|---|---|---|
| RF08 | O sistema deve exibir um resumo diário de calorias e macronutrientes consumidos versus a meta do usuário | Alta |
| RF09 | O sistema deve emitir alertas amigáveis quando o usuário estiver próximo ou acima da meta calórica diária | Média |
| RF10 | O usuário deve poder visualizar o histórico de refeições por dia e semana | Média |

### 5.4 Receitas e Sugestões

| Código | Requisito | Prioridade |
|---|---|---|
| RF11 | A IA deve sugerir receitas simples com base nos alimentos que o usuário costuma consumir | Média |
| RF12 | As receitas devem exibir as informações nutricionais principais (calorias, proteínas, carboidratos e gorduras) | Média |
| RF13 | O usuário deve poder salvar receitas favoritas para acesso posterior | Baixa |

### 5.5 Chat com IA

| Código | Requisito | Prioridade |
|---|---|---|
| RF14 | O assistente deve responder perguntas abertas sobre alimentação, nutrição e saúde em linguagem natural | Alta |
| RF15 | O chat deve entregar dicas e conteúdos sobre saúde e nutrição de forma contextual, integrada à conversa | Média |
| RF16 | O histórico de conversa deve ser mantido para que a IA compreenda o contexto das interações anteriores | Alta |

---

## 6. Equipe

| GitHub | Nome |
|---|---|
| [@Amandalara](https://github.com/Amandalara) | Amanda Lara Duarte |
| [@ClaraTeoMorais](https://github.com/ClaraTeoMorais) | Clara Teodósio Morais | 
| [@Erm2k8](https://github.com/Erm2k8) | Ermesson Andrade | 
| [@Heitorfrancab](https://github.com/Heitorfrancab) | Heitor de França | 
| [@thelucascassio](https://github.com/thelucascassio) | Lucas Cássio Araújo | 
| [@Renato-Richard](https://github.com/Renato-Richard) | Renato Richard |

---

## 7. Histórico de Versões

| Versão | Data | Autor | Descrição |
|---|---|---|---|
| 0.1 | 30/03/2026 | Equipe | Esboço inicial do PRD |

---

*Este documento é um rascunho em evolução. Seções marcadas com "A definir" requerem alinhamento da equipe antes da próxima versão.*
