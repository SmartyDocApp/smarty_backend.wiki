## Vision Statement

Intelligent Document Management System (IDMS) – Phase 1
Phase 1 lays the foundation for a comprehensive document ecosystem combining personal management and collaboration, while preparing for the evolution toward a cognitive social platform in later phases.

Phase 1 – Expanded Features
1. Core Document Management
Intuitive interface with light/dark mode

Upload/download documents with preview

Manual categorization and tag system

Basic full-text search

2. Collaborative Workspaces
Creation and management of workspaces

Simple hierarchical structure (folders/sections)

Role-based access control

Integrated text chat per workspace

3. Complete Document Circulation
Individually managed personal documents

Shared workspace documents

Bidirectional sharing:

Personal → Workspace

Workspace → Personal

Origin metadata to track document sources

4. User & Permission System
Three role levels:

Administrators (global management)

Content Creators (e.g., teachers)

Participants (e.g., students)

Granular permissions on documents and workspaces

Technical Architecture
Frontend (React)
Dual-context interface:

Personal Space (My Documents)

Collaborative Workspaces

Interface components for:

Document management

Navigation between spaces

Real-time communication

Content preview

Backend (Spring Boot)
RESTful API for CRUD operations

WebSockets for real-time features (chat)

Document services with complex reference model

Multi-level authorization system

Hybrid Storage
MySQL:

Structured metadata

User/document/workspace relationships

Permissions and access controls

MongoDB:

Document content

Chat messages

Flexible and extensible data

User Workflow
1. For a Standard User (Student)
css
Copier
Modifier
┌─────────────────────────┐                  ┌─────────────────────────┐
│                         │  ┌───────────┐   │                         │
│                         │  │           │   │                         │
│    PERSONAL SPACE       │◄─┤  SHARING  ├──►│    WORKSPACE AREAS      │
│                         │  │           │   │                         │
│                         │  └───────────┘   │                         │
└─────────────────────────┘                  └─────────────────────────┘
  ▲ Upload documents         Bidirectional     Real-time collaboration  
  ▲ Organization             document flow     Chat-based communication  
  ▲ Categorization                              Contextual sharing  
2. For a Content Creator (Teacher)
Create and manage workspaces

Add/remove participants

Distribute documents

Animate discussions

Structure content organization

3. For an Administrator
Manage users

Supervise workspaces

System configuration

Performance monitoring