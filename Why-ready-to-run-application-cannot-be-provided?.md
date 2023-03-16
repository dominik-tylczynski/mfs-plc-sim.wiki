Even though the simulator is made available open source and copyleft as [the GitHub repository](https://github.com/dominik-tylczynski/mfs-plc-sim) and [a jar file with the emulator](https://github.com/dominik-tylczynski/mfs-plc-sim/blob/master/mfsplc.jar) is provided, it still proves difficult to deploy.

Therefore, it needs some clarification why I have not provided self contained, ready to run application. 

The PLC emulator uses [SAP Java Connector library](https://support.sap.com/en/product/connectors/jco.html) to communicate with the backend SAP EWM system. The library is simply indispensable.

SAP Java Connector is licensed by SAP the same way as any other connector (_Source: [SAP Connectors](https://support.sap.com/en/product/connectors.html)_):
![img](https://github.com/dominik-tylczynski/mfs-plc-sim/blob/master/assets/Screenshot_2023-03-09_16-29-27%20(1).png) 

In the lay terms, JCo is free of charge for SAP customers. However redistribution is prohibited.

Initially, I was not sure if providing a jar file including the JCo library is considered redistribution or not. Therefore I have addressed SAP support with the question to BC-MID-CON-JCO component:

>I have developed an open source PLC emulator to facilitate SAP EWM-MFS implementation. The emulator is available free of charge under copyleft AGPL-3.0 license as a github repository: https://github.com/dominik-tylczynski/mfs-plc-sim
>
>I have also published several articles about the project: https://blogs.sap.com/tag/opensource-plc-emulator/
>
>The emulator utilizes SAP Java Connector library.
>
>The question is if under SAP JCo license terms it is allowed to build and make available in the GitHub repository a self-contained jar file with SAP JCo included in the jar file. That would make it much easier for user to deploy and run the emulator – see the comments under the blog https://blogs.sap.com/2023/01/23/how-to-setup-and-run-plc-emulator-for-sap-ewm-mfs/
>
>Evidently users are not that familiar with running Java apps with external library. A jar file with all required libraries would make it much easier for them.

Unfortunately, the response from the product owner of Connectors is unequivocal:

>the [license terms](https://support.sap.com/en/product/connectors.html?anchorId=section_561121760) are pretty clear about this: redistribution is not allowed. There are certainly pros and cons for redistribution of JCo libraries, but currently SAP is of the opinion that the pros are less important than the cons (and actually the same is true for other connectors as well, NCo, NW RFC). Therefore, SAP cannot allow you such a bundling.

By that, a provision of ready to run application is expressis verbis forbidden. The best I can do is to provide a jar application that depends on external libraries, which I have already done.