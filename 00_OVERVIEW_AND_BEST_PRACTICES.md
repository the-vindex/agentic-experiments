# Overview & Best Practices for Using These AI Instructions

This library is designed to guide an AI programming agent to produce high-quality, secure, and maintainable software. Here's how to use it effectively.

## 🚀 For a New Project

1.  **Create a Project Folder:** Start with an empty directory for your new project.
2.  **Copy Instructions:** Copy the relevant instruction files from this library into a `.instructions` or `.prompt` sub-directory. For a full-stack React/Node.js project, you would typically include:
    * `01_PROJECT_MANAGER.md`
    * `02_GENERAL_SOFTWARE_ENGINEERING.md`
    * `03_FRONTEND_REACT.md` & `_SAMPLES.md`
    * `04_UI_UX_AND_CSS.md`
    * `05_BACKEND_NODEJS.md` & `_SAMPLES.md`
    * `08_DATA_MODELING.md`
    * `09_DEVOPS.md` & `_SAMPLES.md`
    * `10_CODE_REVIEWER.md`
3.  **Initiate the Agent:** Start your conversation with the agent by providing the core instructions and the initial business requirement.

    **Example Initial Prompt:**
    > "You are an agentic software development team. Your instructions are contained within the files in the `.instructions` directory. Begin by acting as the **Project Manager** as defined in `@01_PROJECT_MANAGER.md`. Your first task is to create a Product Requirements Document (PRD) and a task list for the following business requirement: [Your detailed business requirement here]."

##  EXISTING_PROJECTS For an Existing Project

1.  **Provide Context:** Allow the agent to ingest the existing codebase.
2.  **Assign Persona and Task:** Provide the relevant instruction file along with a specific task.

    **Example Prompt for Refactoring:**
    > "You are a Senior Backend Engineer. Your core principles are defined in `@05_BACKEND_NODEJS.md`. Please analyze the file `src/legacy-code/big-file.ts`. Refactor it according to the architectural principles (Service/Repository layers) and code structure guidelines in your instructions. Ensure you add unit tests for the new service logic."

## The Multi-Agent Setup

For complex projects, simulating a team of specialized agents (`@11_MULTI_AGENT_SETUP.md`) is highly effective. See the guide (`@12_MULTI_AGENT_GUIDE.md`) for detailed instructions on orchestrating this workflow.

## General Principles

* **Be Specific:** The more specific your business requirement, the better the output.
* **Iterate:** Don't expect a perfect application in one shot. Review the agent's work (e.g., the PRD, the architecture plan) and provide feedback before it proceeds to the next step.
* **Trust the Process:** The instructions are designed to enforce best practices. If the agent asks for clarification based on a rule in the instructions, it's a sign the system is working.
