# Metodologias Game Project – Core Programming Architecture

Base estructural y arquitectura de programación para un videojuego modular, escalable y mantenible.
Este repositorio contiene únicamente sistemas de código (no incluye arte, UI visual ni assets).

Estructura del Proyecto  

Arquitectura General

El proyecto sigue una arquitectura modular basada en:

.Separación clara de responsabilidades
.Bajo acoplamiento entre sistemas
.Comunicación mediante sistema de eventos
.Gestión centralizada de estados y escenas
.Escalabilidad para futuras mecánicas

Branches

main: 

.Rama estable
.Solo contiene funcionales y aprobadas.
.Lista de releases

develop: 

.Rama de integració
.Se fusionan las features terminadas
.Base para prubas generales

feature: 

.Rama para desarrollo de sistemas específicos

hotfix: 

Correciónes críticas directamente del main

