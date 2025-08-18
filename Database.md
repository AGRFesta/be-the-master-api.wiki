# Database Schema – Be the Master!

This document describes the **PostgreSQL** database schema for the **Be the Master!** application.  
The system uses the **pgvector** extension for vector storage and semantic search, and organizes game-related data into chunks of text, their translations, and associated vector embeddings.

## Overview

The schema resides in the **`btm`** namespace and focuses on three core tables:

- **Chunks (`chunks`)** – Atomic pieces of text classified by game and topic.  
- **Translations (`translations`)** – Multilingual versions of chunks with an embedding status.  
- **Embeddings (`embeddings`)** – Vector representations of translated text for semantic retrieval.

Enums are used to strictly control allowed values for games (`game_enum`), embedding status (`embedding_status_enum`), and content type (`topic_enum`).

---

## Entity–Relationship Diagram v0.1

```mermaid
erDiagram
    %% ======================
    %% ENUMS (represented as note-like entities)
    %% ======================
    game_enum {
        ENUM MAUSRITTER
        ENUM MORG_BORK
        ENUM BLOOD_BOWL
        ENUM DND
        ENUM WILDSEA
        ENUM SALVAGE_UNION
        ENUM TRENCH_CRUSADE
        ENUM FULL_SPECTRUM_DOMINANCE
    }

    embedding_status_enum {
        ENUM UNEMBEDDED
        ENUM IN_PROGRESS
        ENUM EMBEDDED
    }

    topic_enum {
        ENUM RULE
        ENUM LORE
    }

    %% ======================
    %% TABLES
    %% ======================

    btm_chunks {
        UUID id PK "Primary Key"
        game game_enum "Game this chunk belongs to"
        topic topic_enum "Type of content (RULE, LORE)"
        TIMESTAMP created_on "Creation timestamp"
        TIMESTAMP updated_on "Last update timestamp (nullable)"
    }

    btm_translations {
        UUID id PK "Primary Key"
        UUID chunk_id FK "References btm_chunks(id)"
        TEXT language_code "ISO language code (e.g., en, it)"
        TEXT text "Translated text"
        embedding_status_enum embedding_status "Embedding process status"
        TIMESTAMP created_on "Creation timestamp"
    }

    btm_embeddings {
        UUID id PK "Primary Key"
        UUID translation_id FK "References btm_translations(id)"
        VECTOR(1024) vector "1024-dimensional embedding vector"
        TIMESTAMP created_on "Creation timestamp"
    }

    %% ======================
    %% RELATIONSHIPS
    %% ======================
    btm_chunks ||--o{ btm_translations : "has"
    btm_translations ||--o{ btm_embeddings : "has"
