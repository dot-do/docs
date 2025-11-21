# Agents

In the **Business-as-Code** paradigm, Agents represent the active entities—virtual employees, services, or automated processes—that execute tasks, fulfill roles, and collaborate within teams to achieve business objectives.

## Overview

Agents are organized by their individual identities, the roles they perform, and the teams they belong to. This structure allows for flexible assignment of responsibilities and capabilities.

## Structure

The `Agents/` directory is organized into three primary categories:

### 1. Names (`Agents/Names/`)
Individual identities of agents in the system. These can be considered unique instances of "virtual employees."
- **Amy**
- **Martha**
- **Priya**
- **Reed**
- **Tom**

### 2. Roles (`Agents/Roles/`)
Functional responsibilities and job descriptions assigned to agents.
- **CMO** (Chief Marketing Officer)
- **CPO** (Chief Product Officer)
- **CTO** (Chief Technology Officer)

### 3. Teams (`Agents/Teams/`)
Organizational units where agents collaborate.
- **Dev** (Development)
- **Marketing**
- **Sales**
- **Support**

## Relationships

- **Agents** are assigned **Roles**.
- **Agents** are members of **Teams**.
- **Agents** perform **Actions** and **Tasks**.
- **Agents** utilize **Tools** and **Skills**.

## Integration

Agents are a core part of the platform ontology, interacting with:
- **.db/Agents.mdx**: Database definitions and schemas for agent entities.
- **Platform/Functions/Agentic.md**: Functional logic defining agent behaviors and autonomy.
- **Things/AI/**: Definitions of the AI Labs, Models, and Providers that power the agents.
