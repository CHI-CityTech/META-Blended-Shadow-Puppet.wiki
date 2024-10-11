# GitHub - WorldAnvil Integration System

## Project Overview

This project proposes integrating **GitHub** and **WorldAnvil** using their existing APIs to create a collaborative system that enhances project workflows for initiatives like **Blended Shadow Puppet (BSP)**. The goal is to synchronize assets, world-building narratives, and media files between the two platforms, allowing contributors to efficiently manage and version-control creative and technical elements.

The project will begin with a research phase to determine whether the existing **WorldAnvil API** and **GitHub REST API** can be directly utilized or adapted for CHI’s needs, ensuring adherence to the Center for Holistic Integration’s guiding principle of using existing resources wherever possible to avoid duplicating effort.

---

## Statement of Work (SoW)

### Project Name: 
**GitHub - WorldAnvil Integration System**

### Prepared for:  
**Center for Holistic Integration (CHI)**  
**Project Lead:** Dr. David B. Smith

### Scope of Work

This project focuses on leveraging the existing **WorldAnvil** and **GitHub** APIs to facilitate collaboration between developers, world-builders, and creative teams working on projects like **BSP**. The research phase will assess how well the APIs can meet CHI’s integration requirements and whether custom development is necessary.

### Key Deliverables

1. **Research Phase:**
   - **WorldAnvil API** and **GitHub REST API** documentation will be reviewed.
     - [WorldAnvil API Documentation](https://www.worldanvil.com/api/external/boromir/documentation)
     - [GitHub REST API Documentation](https://docs.github.com/en/rest?apiVersion=2022-11-28)
   - Determine whether the APIs can be adapted to handle real-time synchronization of assets (narratives, media, etc.) between the platforms.
   - Evaluate the need for any additional API development or middleware to meet CHI’s integration goals.

2. **API Customization (if needed):**
   - If the existing APIs do not fully meet the requirements, develop middleware or a custom API to enable deeper synchronization, such as:
     - Synchronizing version control data from GitHub into WorldAnvil.
     - Updating narrative and media files between platforms in real-time.
     - Bi-directional sync capabilities for seamless updates on both platforms.

3. **Collaboration & Workflow Tools:**
   - Automate push/pull operations between GitHub and WorldAnvil.
   - Enable version control for WorldAnvil assets via GitHub.

4. **User Interface Enhancements:**
   - Build UI elements within WorldAnvil that allow tracking changes and managing version history for assets synced with GitHub.
   - Ensure that notifications for updates between platforms are real-time and accessible.

5. **Testing and Validation:**
   - Perform extensive testing on the integrated system using the BSP project as a real-world test case.
   - Optimize performance and resolve any integration bugs.

---

## Project Phases

1. **Phase 1: Research and Evaluation (2-3 weeks)**
   - Review **WorldAnvil** and **GitHub REST API** documentation.
   - Assess whether existing APIs can support the desired integration without significant modification.
   - Report on whether a custom API or middleware is necessary.

2. **Phase 2: API Customization or Middleware Development (if required) (3-5 weeks)**
   - Develop middleware to synchronize project assets and world-building narratives if needed.
   - Implement real-time updates between GitHub and WorldAnvil.

3. **Phase 3: Collaboration and Workflow Enhancements (4 weeks)**
   - Develop tools to automate asset syncing and push/pull requests between platforms.
   - Implement UI for managing GitHub-based version control within WorldAnvil.

4. **Phase 4: Testing and Debugging (3 weeks)**
   - Validate the integration with real-world data from the BSP project.
   - Optimize system performance and resolve any issues.

5. **Phase 5: Deployment and Documentation (2 weeks)**
   - Deploy the system for wider CHI projects.
   - Deliver comprehensive user guides and documentation for students and project contributors.

---

## Required Resources

- **Project Manager**: Oversees milestones and team coordination.
- **API Developer(s)**: Specializes in API integration and middleware development.
- **Research Analyst**: Responsible for the research phase and assessing API capabilities.
- **UI/UX Designer**: Designs the interface for managing version control and asset synchronization within WorldAnvil.
- **QA Tester**: Tests integration for seamless operation.

### Milestones

- **Weeks 1-3**: Complete research and evaluation of WorldAnvil and GitHub APIs.
- **Weeks 4-8**: Develop API or middleware if required.
- **Weeks 9-12**: Enhance collaboration tools and build the user interface.
- **Weeks 13-15**: Conduct testing and resolve bugs.
- **Weeks 16-17**: System deployment and final documentation.

---

## Technical Requirements

### Functional Requirements
- **Research of Existing APIs**: Ensure the WorldAnvil and GitHub APIs meet project requirements before custom development.
- **Middleware Development (if necessary)**: Develop middleware to connect the two platforms if existing APIs don’t support the required functionality.
- **Push/Pull Requests**: Automate updates between GitHub and WorldAnvil in real-time.

### Non-Functional Requirements
- **Scalability**: Must support multiple CHI projects.
- **Data Security**: Secure the synchronization of assets across platforms.
- **Reliability**: Ensure consistent and accurate data syncing.

### Tools and Technologies
- **WorldAnvil API**: Used for syncing world-building assets and narratives.
- **GitHub REST API**: Used for managing version control and code repositories.
- **OAuth**: For secure authentication and access control.
- **Backend Framework**: Node.js or Django for server-side operations and API management.

---

## Success Criteria

- Successful **integration** of GitHub and WorldAnvil through their APIs or custom middleware.
- Real-time **version control** and synchronization of assets between platforms.
- Usability validated through pilot testing on the BSP project.

---

## Why This Approach?

This approach aligns with CHI’s core principle of **holistic integration**—evaluating existing solutions before embarking on custom development to avoid duplicating effort. If the **WorldAnvil API** and **GitHub REST API** can meet project needs, we’ll proceed with their implementation. Otherwise, we will develop the necessary middleware to ensure seamless integration.

The system will support the BSP project, offering a robust framework for world-building and interdisciplinary collaboration, while maintaining alignment with CHI’s mission to support integrative, real-world projects across academic disciplines.
