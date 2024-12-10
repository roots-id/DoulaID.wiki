The C4 diagrams are a powerful tool for visualizing and understanding the architecture of software systems. They provide a clear and structured way to represent the architecture at different levels of detail. Here, we present the C4 diagrams for the DoulaID WebAPP.

## Context

The Context diagram shows the DoulaID system as a whole and its interactions with external entities

```mermaid
    C4Dynamic 
    title DoulaId Ecosystem
    
    Enterprise_Boundary(DoulaId,"DoulaId"){
        Person(DoulaIdAdmin, "DoulaId Admin", "Does things")
        System(DoulaIdWebApp, "DoulaId Web App", "Certify Doulas for Birth and postpartum")                        
    }

    Enterprise_Boundary(DoulaBoundary,""){
        Person(Doula, "Doula", "A Doula interested in <br> Medicaid enrollment for reimbursement")
    }
    
    Enterprise_Boundary(External, "External Organizations and services"){
        System_Ext(DCO, "Doula Certification Org.", "Certify Doulas for birth <br> and postpartum")
        System_Ext(Insurance, "Insurance Company", "Provides professional <br> liability insurance")
        System_Ext(CJIS, "Criminal Justice <br> Information Services", "Provides Fingerprint <br> Background Personal Check")
        System_Ext(NPPES, "National Plan & Provider <br> Enumeration System", "Provides the NPI")
        System_Ext(SDAT, "State Department of <br> Assessments and Taxation", "Provides the SDAT")   
        System_Ext(ePREP, "ePREP", "Maryland Medicaid’s online portal", "Processes application and provides Medicaid ID.")      
    }

    Rel(DCO, Doula, "Certifies")
    Rel(Insurance, Doula, "Insures")
    Rel(CJIS, Doula, "Checks")
    Rel(NPPES, Doula, "Registers")
    Rel(SDAT, Doula, "Registers")
    Rel(ePREP, Doula, "Registers")

    Rel(Doula, DoulaIdWebApp, "Uses")
    Rel(DoulaIdAdmin, DoulaIdWebApp, "Uses")

    UpdateElementStyle(DoulaBoundary, $legendText=" ")







```
## Containers

The Container diagram breaks down the DoulaID WebApp into containers. It provides a detailed view of how different system parts interact and work together.

```mermaid
    C4Dynamic
    title DoulaId Webb App

    Enterprise_Boundary(External, "External Organizations and services"){
        System_Ext(ePREP, "ePREP", "Maryland Medicaid’s online portal")
    }
    Person(Doula, "Doula", "Does things")
    Person(DoulaIdAdmin, "DoulaId Admin", "Does things")
    
    System_Boundary(DoulaIdWebApp,"DoulaId Web App"){   
        Container(WebAppUI, "WebAppUI")  
        Container(WebAppBackEnd, "WebAppBackEnd")     
        ContainerDb(WebAppDB, "WebAppDB")
        Container(DoulaIdAPI, "DoulaIdAPI")
        Container(vLEIServer, "vLEIServer")
        Container(vLEIVerifier, "vLEIVerifier")
        System(witnessNetwork, "WitnessNetwork")
    }

    BiRel(Doula, WebAppUI, "")
    BiRel(Doula, ePREP, "")
    BiRel(DoulaIdAdmin, WebAppUI, "")
    BiRel(WebAppUI, WebAppBackEnd, "")
    BiRel(WebAppBackEnd, DoulaIdAPI, "")
    BiRel(WebAppBackEnd, WebAppDB, "")
    BiRel(DoulaIdAPI, vLEIVerifier, "")
    BiRel(vLEIVerifier, vLEIServer, "")
    BiRel(vLEIVerifier, witnessNetwork, "")

```

## Components

The Component diagram zooms into individual containers to show the internal structure and relationships between components within the containers. This level of detail is useful for understanding the implementation and responsibilities of each part of the system.

[TBC]