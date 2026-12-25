# Asistente IA Privado (RAG) con n8n y Claude para Documentos Internos

Plantilla gratuita en **n8n** para montar un flujo de **Generación Aumentada por Recuperación (RAG)** conectado a documentos internos de empresa mediante la API de **Claude (Anthropic)**, devolviendo respuestas basadas únicamente en el contexto recuperado y citando las fuentes originales.

> Mantenido por [OnlineExpansions](https://onlineexpansions.com/) — Especialistas en [Chatbots IA y Asistentes Virtuales](https://onlineexpansions.com/chatbots-ia-y-asistentes-virtuales/) y [Automatización de Procesos Empresariales](https://onlineexpansions.com/automatizacion-de-procesos-empresariales/).

---

## Descargo de Responsabilidad Técnica y Normativa

Este repositorio ofrece una **arquitectura de referencia técnica** para flujos RAG con n8n. **No constituye asesoramiento jurídico ni certificación de cumplimiento RGPD.** Antes de procesar documentación con datos personales o confidenciales, valida los anexos de tratamiento de datos (DPA), la región de alojamiento y el control de accesos con tu Delegado de Protección de Datos (DPD) o asesoría legal.

---

## Qué incluye `workflow.json`

1. **Webhook de Consulta (`POST /rag-consulta-interna`):** Recibe `{ "question": "...", "department": "...", "chunks": [...] }` desde tu intranet, portal interno o base vectorial (Qdrant / pgvector).
2. **Normalización y Límite de Contexto (Código JS):** Limpia metadatos, limita el volumen de fragmentos inyectados para controlar el consumo de tokens y evita inyecciones básicas de delimitadores.
3. **Consulta Estricata a Claude API (`claude-3-5-haiku-latest`):** System prompt configurado para responder **solo** con información presente en los documentos aportados, citar el ID/título de fuente y responder `"No consta en la documentación interna"` cuando falte evidencia.
4. **Salida JSON Estructurada:** Respuesta lista para mostrar en Slack, Microsoft Teams, frontend web o widget interno.

---

## Requisitos e Instalación Rápida

1. Importa `workflow.json` en tu instancia de **n8n** (self-hosted o cloud).
2. Configura la variable de entorno `ANTHROPIC_API_KEY` en tu servidor n8n (nunca pegues la clave directamente en el nodo JSON).
3. Conecta tu nodo previo de recuperación vectorial (por ejemplo, `Qdrant`, `Postgres pgvector` o `Supabase Vector`) enviando el array `chunks` con `{ id, title, content }`.

> **Seguridad:** Ninguna credencial ni documento real va incluido en este repositorio. Protege el webhook con autenticación Bearer o acceso restringido en red privada/VPN.

---

## Recursos Relacionados

- [Asistente IA Privado para Empresas (RAG con Claude) y Seguridad RGPD](https://onlineexpansions.com/asistente-ia-privado-para-empresas-rag-documentos-rgpd/)
- [Servicios de Chatbots IA y Asistentes Virtuales para Empresas](https://onlineexpansions.com/chatbots-ia-y-asistentes-virtuales/)
- [Automatización de Procesos Empresariales con n8n](https://onlineexpansions.com/automatizacion-de-procesos-empresariales/)

## Licencia

GPLv3 — Autor: Santiago Galán ([onlineexpansions.com](https://onlineexpansions.com)).
