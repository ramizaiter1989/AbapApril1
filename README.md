# AbapApril1: ABAP Cloud class synced with abapGit

![ABAP](https://img.shields.io/badge/ABAP-Cloud-0FAAFF?style=flat-square&logo=sap&logoColor=white)
![Eclipse ADT](https://img.shields.io/badge/Eclipse-ABAP%20Development%20Tools-2C2255?style=flat-square&logo=eclipseide&logoColor=white)
![abapGit](https://img.shields.io/badge/abapGit-versioned-F0AB00?style=flat-square&logo=git&logoColor=white)

## Overview

A small practice repository from April 2026, made while preparing for the SAP certification in ABAP Cloud. It shows the round trip between an ABAP system and Git: a class created in ABAP Development Tools (ADT) and serialised to this repository with abapGit.

## Contents

- `src/zcl_hello_git_demo_001.clas.abap`: a public final class that implements `IF_OO_ADT_CLASSRUN`, so it runs as a console application from Eclipse ADT (F9) and writes a message with `out->write( )`.
- `src/zcl_hello_git_demo_001.clas.xml`, `src/package.devc.xml`: abapGit metadata for the class and its package.
- `.abapgit.xml`: abapGit repository settings (`/src/` start folder, prefix folder logic).

## Try it

1. In an ABAP Cloud system (for example the SAP BTP ABAP environment trial), open the abapGit repositories view in Eclipse ADT.
2. Link this repository to a new package and pull.
3. Open `ZCL_HELLO_GIT_DEMO_001` and run it as an ABAP application (console) with F9.

## Status

Learning exercise, kept small on purpose. In June 2026 I earned the SAP Certified Associate – Back-End Developer – ABAP Cloud certification.

## Author

**Rami Zeaiter**, Lead Full-Stack Developer & Tech Lead · SAP Certified Back-End Developer – ABAP Cloud · [rami-z-company.com](https://rami-z-company.com) · [LinkedIn](https://linkedin.com/in/rami-zeaiter)
