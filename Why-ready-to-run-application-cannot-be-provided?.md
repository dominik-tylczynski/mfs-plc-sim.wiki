Even though the simulator is made available open source and copyleft as [the GitHub repository](https://github.com/dominik-tylczynski/mfs-plc-sim), it still proves difficult to deploy.

I have provided [a jar file with the emulator](https://github.com/dominik-tylczynski/mfs-plc-sim/blob/master/mfsplc.jar) and showed how to run it <TODO add link to wiki page>

Still, it needs some clarification why I have not provided self contained, ready to run application. Let me explain then.

The PLC emulator uses [SAP Java Connector library](https://support.sap.com/en/product/connectors/jco.html) to communicate with the backend SAP EWM system. The library is simply indispensable.

SAP Java Connector is licensed by SAP the same way as any other connector:
![image](https://user-images.githubusercontent.com/38251009/225622255-48f0a3f2-4aad-4a53-98c2-e6f65c124d38.png) _Source: [SAP Connectors](https://support.sap.com/en/product/connectors.html)_


In the lay terms, JCo is free of charge for SAP customers. However redistribution is prohibited.

Initially, I was not sure if providing a jar file including the JCo library is considered redistribution or not. Therefore I have addressed SAP support with the question to BC-MID-CON-JCO component:

I have developed an open source PLC emulator to facilitate SAP EWM-MFS implementation. The emulator is available free of charge under copyleft AGPL-3.0 license as a github repository:
https://github.com/dominik-tylczynski/mfs-plc-sim

I have also published several articles about the project:
https://blogs.sap.com/tag/opensource-plc-emulator/

The emulator utilizes SAP Java Connector library.

The question is if under SAP JCo license terms it is allowed to build and make available in the GitHub repository a self-contained jar file with SAP JCo included in the jar file. That would make it much easier for user to deploy and run the emulator – see the comments under the blog
https://blogs.sap.com/2023/01/23/how-to-setup-and-run-plc-emulator-for-sap-ewm-mfs/
Evidently users are not that familiar with running Java apps with external library. A jar file with all required libraries would make it much easier for them.
