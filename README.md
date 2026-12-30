# Gerenciador de Alunos

Aplicativo móvel para professores organizarem turmas, alunos, notas e eventos escolares. O projeto foi desenvolvido como trabalho de extensão da faculdade.

## Funcionalidades

- Cadastro e login do professor com Firebase Authentication
- Criação, edição, exclusão e seleção da turma atual
- Cadastro, edição, busca e exclusão de alunos vinculados às turmas
- Registro de notas de 0 a 10, incluindo nota de recuperação
- Cálculo de médias e estatísticas por turma ou gerais
- Calendário para criar e excluir eventos, como provas e reuniões
- Gráficos de desempenho, distribuição de médias e comparação entre turmas
- Assistente de análise que gera insights e recomendações a partir do desempenho dos alunos e da turma
- Tema claro e escuro
- Cache local, sincronização com o Firebase, backup e restauração dos dados
- Configurações da conta e limpeza dos dados locais

## Tecnologias

- React Native 0.81.4
- React 19.1.0
- Expo 54.0.13
- JavaScript
- Firebase 12.4.0 (Authentication e Cloud Firestore)
- React Navigation 7
- React Native Paper 5.14.5
- React Native Calendars
- React Native Chart Kit
- AsyncStorage

## Como rodar localmente

Pré-requisitos: Node.js com npm e o aplicativo Expo Go no celular, ou um emulador Android/iOS configurado.

```bash
git clone https://github.com/Linderlly/gerenciador-alunos.git
cd gerenciador-alunos
npm install
npm start
```

Com o servidor do Expo aberto, leia o QR Code com o Expo Go ou use um dos comandos abaixo:

```bash
npm run android
npm run ios
npm run web
```

> Para usar uma instância própria, configure um projeto no Firebase com Authentication e Cloud Firestore e ajuste as credenciais em `config/firebaseConfig.js`.

## Estrutura do projeto

```text
components/  # login, alunos, médias e turmas
config/      # configuração do Firebase
contexts/    # contexto de autenticação
screens/     # boas-vindas, calendário, gráficos, assistente e configurações
services/    # autenticação e acesso aos dados
utils/       # cache, sincronização, análises e backup
App.js       # navegação e temas do aplicativo
```

---

Desenvolvido por [Linderlly Santana](https://github.com/Linderlly) — Engenheira de Software.
