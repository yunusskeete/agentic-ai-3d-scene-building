# agentic-ai-3d-scene-building

This repo provides an overview of a proof-of-concept end-to-end pipeline for building 3D scenes from text prompts and assets using agentic 3D RAG (Retrieval Augmented Generation).

## Overview
End-to-end Scene Building in Action:  
![End-to-end Scene Building in Action!](assets/demo-agentic-ai-3d-scene-building.gif)

Video Demo:  
[![Video Demo](https://img.youtube.com/vi/IO8gYTon0XE/0.jpg)](https://www.youtube.com/watch?v=IO8gYTon0XE)

### End-to-end Scene Building
End-to-end scene building with agentic 3D RAG requires:
- A text prompt (scene description) provided by the user
- A 3D asset catalog (collection of 3D models + metadata)
- A vector database containing object embeddings for the asset catalog (for text-to-3D retrieval, code: [yunusskeete/weaviate-ai-vector-database](https://github.com/yunusskeete/weaviate-ai-vector-database))
- A text embedding of the scene description (for text-to-3D retrieval, code: [yunusskeete/vlm-ai-embedding-services](https://github.com/yunusskeete/vlm-ai-embedding-services))
- A 3D scene generation agent to orchestrate the scene building process (code: [yunusskeete/agentic-ai-3d-scene-builder](https://github.com/yunusskeete/agentic-ai-3d-scene-builder))

This pipeline is depicted in the system architecture diagram below (stream "2. Asset Selection & Positioning").
Running this pipeline depends on successful system and database setup to prepare the requisite asset catalog and vector database.
(See [asset-ingestion-and-understanding](#asset-ingestion-and-understanding) for details.)

### Asset Ingestion and Understanding
The asset ingestion and understanding pipeline - depicted in the system architecture diagram below (stream "1. Asset Ingestion & Understanding") - prepares the asset catalog and vector database for scene by:
- Rendering 3D models using Blender and extracting metadata (code: [yunusskeete/3d-object-renderer](https://github.com/yunusskeete/3d-object-renderer))
- Storing metadata in a document database (code: [yunusskeete/mongodb-metadata-services](https://github.com/yunusskeete/mongodb-metadata-services))
- Embedding object renders and storing embedding vectors in a vector database (code: [yunusskeete/weaviate-ai-vector-database](https://github.com/yunusskeete/weaviate-ai-vector-database))
- Storing the asset catalog (raw 3D models) in a file store (code: [yunusskeete/amazon-s3-storage-services](https://github.com/yunusskeete/amazon-s3-storage-services))

## System Architecture

![System Architecture Diagram](assets/system-architecture-diagram-agentic-ai-3d-scene-building.png)

> **Note:** This diagram highlights limitations in this proof-of-concept implementation of agentic 3D AI scene building.
> These limitations include:
> - 3D object/scene understanding
> - Spatial awareness
> - Spatial reasoning
>
> These limitations are being actively tackled by the research and engineering team at [Spatial Intelligence](https://spatial-intelligence.co.uk).
> The Spatial Intelligence Scene Generation Library, [sisglib](https://github.com/3D-Intelligence/sisglib), is an open-source research/production-ready extension of this proof-of-concept. 
It is actively maintained and developed by [Yunus Skeete](https://github.com/yunusskeete/) - reach out on [LinkedIn](https://uk.linkedin.com/in/yunus-skeete) for more information or to contribute.

## Code & Repositories
* 3D scene generation pipeline: [yunusskeete/agentic-ai-3d-scene-builder](https://github.com/yunusskeete/agentic-ai-3d-scene-builder)
* 3D object ingestion pipeline: [yunusskeete/3d-object-ingestion-pipeline](https://github.com/yunusskeete/3d-object-ingestion-pipeline)
* Asset storage & services: [yunusskeete/amazon-s3-storage-services](https://github.com/yunusskeete/amazon-s3-storage-services)
* Metadata storage & services: [yunusskeete/mongodb-metadata-services](https://github.com/yunusskeete/mongodb-metadata-services)
* Vector database & similarity search: [yunusskeete/weaviate-ai-vector-database](https://github.com/yunusskeete/weaviate-ai-vector-database)
* Text embedding services: [yunusskeete/vlm-ai-embedding-services](https://github.com/yunusskeete/vlm-ai-embedding-services)
* Object rendering: [yunusskeete/3d-object-renderer](https://github.com/yunusskeete/3d-object-renderer)
* Helper functions: [yunusskeete/3d-agentic-rag-utils](https://github.com/yunusskeete/3d-agentic-rag-utils)

> **Note:** The Spatial Intelligence Scene Generation Library, [sisglib](https://github.com/3D-Intelligence/sisglib), is an open-source research/production-ready extension of this proof-of-concept. 
It is actively maintained and developed by [Yunus Skeete](https://github.com/yunusskeete/) - reach out on [LinkedIn](https://uk.linkedin.com/in/yunus-skeete) for more information or to contribute.
