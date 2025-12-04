# Aegency Node-Typen Spezifikation

## Agent Node (AN)
**Funktion**: Unabhängiger Agent, koordiniert Aufgaben
**Spezifikationen**:
- Kommunikationsprotokoll (WebSocket/HTTP2) 
- Authentifizierungsmechanismus (DID-basiert)
- Task-Orchestrierung
- Service-Discovery über Registry Node

## Execution Node (Exec)
**Funktion**: Bereitstellung von Rechenleistung
**Spezifikationen**:
- Container-basierte Ausführung (Docker/Podman)
- Sandboxing für Sicherheit
- Skalierbares Compute-Backend

## Data Node (Data)
**Funktion**: Verwaltung öffentlicher und privater Daten
**Spezifikationen**:
- Verschlüsselte Datenspeicherung
- Zugriffskontrollen
- Daten-Streaming-Protokoll

## Storage Node (Store)
**Funktion**: Persistente Datenspeicherung
**Spezifikationen**:
- IPFS-Integration
- Verschlüsselung auf Client-Seite
- Replikationsmechanismus

## Registry Node (Reg)
**Funktion**: Service-Discovery und -Registrierung
**Spezifikationen**:
- Service-Metadaten-Schema
- Health-Check-Protokoll
- Load-Balancing-Informationen

## Identity Node (ID)
**Funktion**: Decentralized Identity Management
**Spezifikationen**:
- DID (Decentralized Identifiers) Standard
- Verifiable Credentials
- Zero-Knowledge Proofs

## Reputation Node (Rep)
**Funktion**: Qualitätskontrolle und Bewertung
**Spezifikationen**:
- Reputations-Scoring-Algorithmus
- Trust-Netzwerk-Aufbau
- Anti-Sybil-Mechanismen