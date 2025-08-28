# Guide: How to Orchestrate the Multi-Agent Setup

This guide explains how you, the human user, can manage the multi-agent development process. Your role is that of a "Team Lead" or "Product Owner," providing initial direction and final approval.

## 1. Kicking Off the Project

To start, you provide the system prompt that activates the simulation, along with your business requirement.

**Example Kick-off Prompt:**

> "Initiate the multi-agent development team simulation as defined in `@11_MULTI_AGENT_SETUP.md`. Your first agent is the **Product Manager**.
>
> **Business Requirement:** I need a simple blog application. Users should be able to register, log in, create posts with a title and content, and view a list of all posts on the homepage. Only logged-in users can create posts."

## 2. The Development Loop

The AI will now follow the agent handoff process defined in the setup instructions. It will:
1.  Act as the PM to create the PRD and tasks.
2.  Act as the DevOps engineer to set up the project.
3.  Implement features one by one, acting as Engineer and Reviewer.

The AI should inform you of its progress, for example:
> "Acting as **Product Manager**, I have created `PRODUCT_REQUIREMENTS.md` and `TASKS.md`. Now, acting as **DevOps Engineer**, I will initialize the project..."

## 3. Your Role: Intervention and Feedback

While the goal is for autonomy, your feedback is crucial. You can intervene at any stage.

* **Reviewing the PRD:** After the PM creates the initial documents, you can review them.
    > "Pause. Let me review the PRD. The 'Out of Scope' section should also include user comments on posts. Please add that and then continue."

* **Clarifying a Task:** If the agent seems stuck on a task.
    > "For the task 'Create User registration endpoint', ensure you return a JWT upon successful registration."

* **Reviewing Code:** Even though there is a Reviewer agent, you can perform your own review.
    > "After the Engineer completes the 'Login' feature, show me the code for `authService.ts` before you proceed."

## 4. Completing the Project

The simulation concludes when all tasks in `TASKS.md` are marked as complete. The AI will then notify you that the project is finished.
