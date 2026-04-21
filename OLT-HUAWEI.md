<h3 align="center">OLT Huawei - configuração e troubleshooting</h3>
<p align="center">Este documento descreve os principais comandos das OLT Huawei, para o comissionamento e o troubleshooting da OLT.</p>

***
<h4 align="center"> Primeiro acesso na OLT. </h4>

***
> Huawei OLT Default control Card (MCUD,SCUN)<br>
> ETH port IP: 10.11.104.2/24.<br>
> Huawei OLT Standard login: root, password: admin (a partir do R017 = admin123).<br>
> modelo 5600 -> root e admin<br>
> modelo 5800 -> root e admin123<br>

***
<h4 align="center">Alterando o hostname</h4>

***
> MA5603T(config)# sysname OLT-NAME<br>
> OLT-NAME(config)#

***
<h4 align="center">Configurando a Gerencia OutBand</h4>

***
> MA5800-X7(config)# interface meth 0<br>
> MA5800-X7(config-if-meth0)# description Gerencia-Out-Band<br>
> MA5800-X7(config-if-meth0)# ip address 10.99.99.2 30<br>
> MA5800-X7(config-if-meth0)# quit<br>
> MA5800-X7(config)# ip route-static 0.0.0.0 0.0.0.0 10.99.99.1<br>
> ............................................................................................[Gateway]<br>
> MA5800-X7(config)#  display interface meth 0<br>
> MA5800-X7(config)#<br>
> MA5800-X7(config)# display ip routing-table<br>











> 