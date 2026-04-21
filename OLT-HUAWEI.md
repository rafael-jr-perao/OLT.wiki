# OLT HUAWEI

***

<h1 align="center">OLT Huawei - configuração e troubleshooting</h1>
<p align="center"><i>Repository for versioning and project documentation used during the series of articles on GitHub.</i></p>

## Configuração de DATA e HORA
`timezone gmt- 03:00`

`time 2026-04-18 17:35:00`

`time date-format DD-MM-YYYY`

`display time`


### ==============================================================================================================================
### ======== Desbloqueando usuarios bloqueados na OLT Huawei =====================================================================
### ==============================================================================================================================
MA5800-X7(config)# `display terminal user online`

MA5800-X7(config)# `display client `

MA5800-X7(config)#  `client kickoff 2`

--> Para ver se tem usuario bloqueado pelo nome na OLT e desbloquear:

MA5800-X7(config)# display terminal user locked all

MA5800-X7(config)# terminal unlock user

--> Para ver se tem usuario bloqueado pelo IP na OLT e desbloquear:

MA5800-X7(config)# display terminal ip-address locked

MA5800-X7(config)# terminal unlock ip-address




























# Oldcare - Cuidando com amor

## Histórico de revisão

# 1 - Objetivo do documento

## 1.1 - Objetivos

## 1.2 - Abrangência do projeto