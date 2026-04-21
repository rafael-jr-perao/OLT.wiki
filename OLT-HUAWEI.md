<h3 align="center">OLT Huawei - configuração e troubleshooting</h3>
<p align="center"><i>Repository for versioning and project documentation used during the series of articles on GitHub.</i></p>

***
<h4 align="center"> Primeiro acesso na OLT. </h4>

***
Huawei OLT Default control Card (MCUD,SCUN) 
ETH port IP: 10.11.104.2/24. 
Huawei OLT Standard login: root, password: admin (a partir do R017 = admin123).
modelo 5600 -> root e admin
modelo 5800 -> root e admin123

***
<h4 align="center">Desbloqueando usuarios bloqueados na OLT Huawei</h4>

***
> MA5603T(config)# sysname OLT-NAME
> OLT-NAME(config)#






> MA5800-X7(config)# `display terminal user online`

> MA5800-X7(config)# `display client `

> MA5800-X7(config)#  `client kickoff 2`

> --> Para ver se tem usuario bloqueado pelo nome na OLT e desbloquear:

> MA5800-X7(config)# display terminal user locked all

> MA5800-X7(config)# terminal unlock user

> --> Para ver se tem usuario bloqueado pelo IP na OLT e desbloquear:

> MA5800-X7(config)# display terminal ip-address locked

> MA5800-X7(config)# terminal unlock ip-address


***
<h4 align="center">Desbloqueando usuarios bloqueados na OLT Huawei</h4>

***








