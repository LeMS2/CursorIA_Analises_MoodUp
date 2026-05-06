# MoodUp - Contexto do Projeto

## Arquitetura Geral 
O sistema MoodUp é dividido em: 

- Frontend: React Native com Expo
- Backend: Laravel (API REST)
- Banco de Dados: Supabase (PostgreSQL)
- Deploy: Render com Docker

## Funcionalidades atuais
- Autenticação de usuário (login/registro)
- Registro de humor
- Comunicação com API backend
- Persistência de dados no banco

## Estrutura do Projeto
- /moodup_front → aplicação mobile (React Native)
- /moodup_back → API Laravel
- /machine learning → modelo em Python para análise de dados
- /requisitos → documentos com regras e necessidades do sistema

## Objetivo do Projeto
Criar um sistema que monitora o humor do usuário e evolua para:

- Aplicação de machine learning para análise de padrões
- Geração de sugestões automáticas baseadas nos dados do usuário

## Situação atual
- Frontend e backend integrados
- Machine learning desenvolvido, porém ainda não integrado ao backend
- Requisitos definidos, mas não totalmente implementados

## Documentos de Requisitos

Na pasta /requisitos existem documentos que descrevem:

- Cronograma de apresentações com entregas esperadas em cada etapa
- Requisitos do trabalho de machine learning em Python

Esses documentos devem ser usados como base para avaliar o sistema.

## Instruções para análise

A análise deve:

- Comparar o que foi implementado com os requisitos
- Identificar funcionalidades completas, incompletas e ausentes
- Apontar o que falta para atender os requisitos
- Priorizar itens mais urgentes para próximas entregas
- Sugerir melhorias técnicas quando necessário