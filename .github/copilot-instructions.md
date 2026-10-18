# GitHub Copilot Instructions for Plasteel Surgery (Continued) Mod

## Mod Overview and Purpose

**Mod Name:** Plasteel Surgery (Continued)

**Mod Description:**
This mod aims to harness the futuristic world of RimWorld to allow colonists to undergo surgeries for body transformation, leveraging the advanced properties of plasteel. Drawing on the original work by Neon1028, this updated version adds new support such as modifying BB-bodys and includes language translations like Chinese. While this mod offers a blend of cosmetic and functional surgeries, it's out of date as of version 1.1. The updated iteration can be found courtesy of Mlie.

## Key Features and Systems

- **Body Modification:** Enables surgeries to change the body type to Fat, Thin, Hulking, Masculine, or Feminine.
- **Sex Reassignment:** Allows changing a pawn's biological sex without altering their body type.
- **Laryngoplasty:** Corrects an Annoying Voice, Creepy Breathing, or any previous botched laryngoplasty.
- **Immunity Boost:** Removes the Sickly trait or adds the Super Immune trait.
- **Facial Reconstruction:** Offers tiered surgery options for altering a pawn's beauty level with potential for complication if surgeries fail.

## Coding Patterns and Conventions

- Classes and methods follow C# naming conventions, utilizing PascalCase.
- Utilization of base classes like `BaseAlterSex` and `BaseAlterBody` to encapsulate shared functionality.
- Clear, descriptive method names such as `ApplyOnPawn`, `GetPartsToApplyOn`, and `GetChange`.
- Logical separation of code into well-structured C# files for each surgical operation.

## XML Integration

The XML files are structured to define necessary elements that integrate with the RimWorld engine:
- **HediffDefs:** Defines the specific afflictions and enhancements a colonist can have.
- **RecipeDef:** Specifies the detailed steps and requirements for the various surgeries.
- **ResearchProjectDef & ResearchTabDef:** Sets out the research progression required to unlock advanced surgical techniques.

## Harmony Patching

Harmony is a library used for runtime modification within RimWorld:
- Used to alter core game methods to introduce new functionality without modifying the game's original code directly.
- Patches are defined in XML files and are integral for making this mod compatible with others, as demonstrated in `Patch_Mod_FemaleBB.xml`.

## Suggestions for Copilot

- When generating code, ensure adherence to existing naming conventions and patterns.
- Propose code completions that reflect the logic and structure outlined in similar classes, e.g., surgical operations.
- Suggest detailed XML tags and attributes that align with existing XML file structure to ensure smooth integration.
- Offer Harmony patch templates to facilitate runtime method modification safely.
- Encourage the use of comments to document complex operations, improving code maintainability.

By following these guidelines, contributors and developers using GitHub Copilot can effectively maintain and extend the functionality of the Plasteel Surgery (Continued) mod.


This instructional markdown provides a comprehensive guide to understanding and contributing to the Plasteel Surgery (Continued) mod project, specifically tailored for use with GitHub Copilot.

## Project Solution Guidelines
- Relevant mod XML files are included as Solution Items under the solution folder named XML, these can be read and modified from within the solution.
- Use these in-solution XML files as the primary files for reference and modification.
- The `.github/copilot-instructions.md` file is included in the solution under the `.github` solution folder, so it should be read/modified from within the solution instead of using paths outside the solution. Update this file once only, as it and the parent-path solution reference point to the same file in this workspace.
- When making functional changes in this mod, ensure the documented features stay in sync with implementation; use the in-solution `.github` copy as the primary file.
- In the solution is also a project called Assembly-CSharp, containing a read-only version of the decompiled game source, for reference and debugging purposes.
- For any new documentation, update this copilot-instructions.md file rather than creating separate documentation files.


## Hard rules (must follow)
- Do NOT run commands that modify the repo (no git commit, git apply, dotnet format) unless explicitly asked.
- Prefer minimal reads: read only the smallest code region needed (around the suspicious lines).
- When mentioning SonarQube issues, automatically use the SonarQube MCP service to fetch and address issues instead of making inferred fixes without querying SonarQube first.
- When mentioning the rimworld log, automatically use the Rimworld MCP service to fetch the log.

