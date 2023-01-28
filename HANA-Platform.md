Welcome to the HANA-PLATFORM wiki!

[The SAP HANA Developer's Information Atlas](https://help.sap.com/docs/SAP_HANA_PLATFORM/8cf925dacce941f3a57a3ba94385c024/a8199cdde87842fe8812a33caff19961.html)

![image](https://user-images.githubusercontent.com/12990241/215223068-6b4f8de1-8650-48df-8050-f58cb3c5aa07.png)

[SAP HANA Business Function Library (BFL)](https://help.sap.com/docs/SAP_HANA_PLATFORM/aa94b47610d545f28dd90711580350d6/e06b05acf7be467696bb63a4e5566d18.html)
To confirm that the BFL functions were installed successfully, you can check the following three public views:
sys.afl_areas
sys.afl_packages
sys.afl_functions
These views are granted to the PUBLIC role and can be accessed by anyone.
SELECT * FROM "SYS"."AFL_AREAS" WHERE AREA_NAME = 'AFLBFL';
SELECT * FROM "SYS"."AFL_PACKAGES" WHERE AREA_NAME = 'AFLBFL';
SELECT * FROM "SYS"."AFL_FUNCTIONS" WHERE AREA_NAME = 'AFLBFL'; 
[SAP HANA JSON Document Store Guide](https://help.sap.com/docs/SAP_HANA_PLATFORM/3e48dd3ad36e41efbdf534a89fdf278f/b4518419653e44daad99c285039b29c5.html)

[SAP HANA Client Interface Programming Reference](https://help.sap.com/docs/SAP_HANA_CLIENT/f1b440ded6144a54ada97ff95dac7adf/ce5509c492af4a9f84ee519d5659f186.html)

[SAP HANA Deployment Infrastructure (HDI) ](https://help.sap.com/docs/SAP_HANA_PLATFORM/3823b0f33420468ba5f1cf7f59bd6bd9/4077972509f5437c85d6a03e01509417.html)

[SAP HANA Core Data Services (CDS)](https://help.sap.com/docs/SAP_HANA_PLATFORM/09b6623836854766b682356393c6c416/0b1eb07d74ec4f91947ff4cc4f557429.html)

[CDS – One Concept, Two Flavors](https://blogs.sap.com/2015/07/20/cds-one-model-two-flavors/)

[SAP HANA Development Metro Map](https://help.sap.com/docs/SAP_HANA_PLATFORM/9b9bd47a89bc4313b211ce20d7038f75/ce09777b65af4763a102e46acce29e2c.html)

Hana Studio

Hana Cockpit

Hana Client

SAP WebIdE

Business Application Studio

Eclipse ADT

Visual Studio Code


 

