# Tasks for Physical AI & Humanoid Robotics Textbook

## Phase 1: Setup

- [ ] T001 Create Docusaurus project skeleton at `.`
- [ ] T002 Configure Docusaurus `docusaurus.config.js` for sidebar structure
- [ ] T003 Set up GitHub Actions workflow for Docusaurus deployment to GitHub Pages in `.github/workflows/deploy.yml`

## Phase 2: Foundational

- [ ] T004 Generate base directories for Introduction, Module 1-4, Capstone, and Appendix in `/docs/`
    - `/docs/intro/`
    - `/docs/module-1-ros2-nervous-system/`
    - `/docs/module-2-digital-twin-simulation/`
    - `/docs/module-3-ai-robot-brain/`
    - `/docs/module-4-vision-language-action-robotics/`
    - `/docs/capstone-full-humanoid-system/`
    - `/docs/appendix-setup-tools-troubleshooting/`
- [ ] T005 Prepare MDX templates for conceptual explanations, diagrams, code blocks, and exercises in a `templates/` directory
- [ ] T006 Implement a basic Docusaurus build test (`npm run build`) in `.github/workflows/build-test.yml`
- [ ] T007 Implement a basic Docusaurus link checking process in `.github/workflows/link-check.yml`

## Phase 3: Overall Textbook Structure (US1)

- [ ] T008 [US1] Create initial Docusaurus configuration files for the main site in `docusaurus.config.js`
- [ ] T009 [US1] Define sidebar items for Introduction, Capstone, and Appendix in `docusaurus.config.js`
- [ ] T010 [US1] Implement initial Docusaurus page for Introduction in `/docs/intro.md`
- [ ] T011 [US1] Implement initial Docusaurus page for Capstone in `/docs/capstone-full-humanoid-system/index.md`
- [ ] T012 [US1] Implement initial Docusaurus page for Appendix in `/docs/appendix-setup-tools-troubleshooting/index.md`

## Phase 4: Module Content Structure (US2)

### Module 1 — ROS 2 Nervous System
- [ ] T013 [P] [US2] Create module index page for ROS 2 Nervous System in `/docs/module-1-ros2-nervous-system/index.md`
- [ ] T014 [P] [US2] Create section templates for concepts, diagrams, code, exercises, mini-project, citations, and summary for Module 1
- [ ] T015 [P] [US2] Set up environment for running ROS 2 code examples (e.g., Dockerfile in `code-examples/module-1/`)

### Module 2 — Digital Twin Simulation
- [ ] T016 [P] [US2] Create module index page for Digital Twin Simulation in `/docs/module-2-digital-twin-simulation/index.md`
- [ ] T017 [P] [US2] Create section templates for concepts, diagrams, code, exercises, mini-project, citations, and summary for Module 2
- [ ] T018 [P] [US2] Set up environment for running Gazebo simulation examples (e.g., Dockerfile in `code-examples/module-2/`)

### Module 3 — AI-Robot Brain (Isaac Sim)
- [ ] T019 [P] [US2] Create module index page for AI-Robot Brain in `/docs/module-3-ai-robot-brain/index.md`
- [ ] T020 [P] [US2] Create section templates for concepts, diagrams, code, exercises, mini-project, citations, and summary for Module 3
- [ ] T021 [P] [US2] Set up environment for running Isaac Sim examples (e.g., Dockerfile in `code-examples/module-3/`)

### Module 4 — Vision-Language-Action Robotics
- [ ] T022 [P] [US2] Create module index page for Vision-Language-Action Robotics in `/docs/module-4-vision-language-action-robotics/index.md`
- [ ] T023 [P] [US2] Create section templates for concepts, diagrams, code, exercises, mini-project, citations, and summary for Module 4
- [ ] T024 [P] [US2] Set up environment for running VLA robotics examples (e.g., Dockerfile in `code-examples/module-4/`)

## Phase 5: Research Approach & Quality Validation (US3)

- [ ] T025 [US3] Document the research process and guidelines for combining robotics documentation and academic papers in `research/research-guidelines.md`
- [ ] T026 [US3] Implement quality validation for APA citations (e.g., pre-commit hook or script in `scripts/validate-citations.py`)
- [ ] T027 [US3] Set up automated runtime testing for code examples within their respective Docker/Ubuntu environments in `.github/workflows/code-example-tests.yml`
- [ ] T028 [US3] Define and document the process for creating and ensuring reproducibility of Mermaid diagrams in `docs/diagram-guidelines.md`

## Phase 6: Polish & Cross-Cutting Concerns

- [ ] T029 Verify all modules meet their respective `/sp.specify` requirements by reviewing `specs/module-X/spec.md`
- [ ] T030 Ensure the Capstone demo is fully functional in simulation at `/docs/capstone-full-humanoid-system/demo.md`
- [ ] T031 Perform final quality check across the entire textbook (citations, code, Docusaurus build)
- [ ] T032 Final deployment to GitHub Pages and verification of live site functionality