*Meetings summaries generated from Zoom AI as part of recording assets. Some editing was done to correct some terms used.*

## Meeting Summary for - CET morning

### Nov 24, 2026 06:50 PM Canberra, Melbourne, Sydney

**Quick recap**

The ESMValTool virtual workshop for November focused on discussing CMIP7 data integration and ocean diagnostics improvements. The team discussed challenges with CMIP7 data including branded variable names, scenario changes, and the need to update variable derivation scripts for approximately 50 diagnostics. They decided to create project boards to track work on CMIP7 data integration and REF diagnostic additions, with general agreement to update general-purpose recipes rather than create separate CMIP7 versions of published work. The ocean diagnostics discussion revealed challenges with native grid handling for NEMO-based models, with participants agreeing that both native grid calculations and regridding approaches would be needed depending on the specific diagnostic requirements. The team also addressed technical issues with intake ESGF configuration and data download stability, with plans to improve these systems for better CMIP7 data access.

**Next steps**

- [Felicity: Create and set up project board for tracking CMIP7 and REF work with appropriate labels](https://github.com/orgs/ESMValGroup/projects/40/views/1)

- All team members: Add issues and tasks to the project board after the session

- Romain: Start organizing the work on the project board

- Team: Review open PRs related to ocean diagnostics that have been added to the project board

- Team: Update existing REF recipes with real CMIP7 data as a priority

- Team: Update variable derivation scripts to handle CMIP7 branding suffixes and other changes

- Team: Decide on approach for handling CMIP5 recipes

- Team: Include CMIP7 examples in general-purpose recipes for easier adoption

- Team: Address technical issues with intake ESGF configuration and stability

- Team: Consider creating backward-compatible diagnostics that support both CMIP6 and CMIP7 data

**Summary**

**Workshop Overview**

Romain explained the workshop's goal was to catch up, share ideas, and collaborate on ongoing projects, with a program including short talks, demos, discussions, and time for coding and testing. The workshop aimed to accommodate participants across at least five time zones, with plans to share notes, presentations, and recordings.

Felicity set up the Zoom with automatic cloud recording, though she noted the recordings might need restricted sharing. Romain outlined the program's topics including CMIP7, REF, ocean diagnostics, evaluation pipelines, and community papers.

**CMIP7 Data Implementation Updates**

The session began with Ranjini introducing a presentation on CMIP7 and REF, with Katja providing details about branded variable names, scenario changes, and model updates in CMIP7 data.

Katja presented updates on CMIP7 data implementation, including configuration details and current status of recipes with CMIP7 data. She noted that CMIP7 scenarios show higher temperatures compared to CMIP6 models and suggested prioritizing the replacement of dummy data in reference recipes with real CMIP7 data as a low-hanging fruit. Ranjini highlighted REF priorities, mentioning that ocean heat content diagnostics were identified as high priority but couldn't be implemented in time due to technical challenges with detrending, and suggested capturing the mean of the PI control as a potential solution.

**CMIP Script Updates Discussion**

Axel raised concerns about the need to update approximately 50 variable derivation scripts for CMIP7 data, as current scripts are hard-coded and no longer compatible due to changes in MIP naming conventions and requirements for branding suffixes and frequencies. The team discussed two potential approaches: directly updating the existing scripts or implementing a more general solution using default value tables. They also addressed the challenge of handling CMIP5 recipes, considering whether to update them for CMIP6 and CMIP7 data or retire older scripts from published work. The group agreed to set up project boards on GitHub to organize the workshop's work, and Birgit noted that adding diagnostics to the REF officially requires approval from the REF board, though unofficial versions could be prepared in advance.

**Project Boards and Process Updates**

The team discussed creating project boards to track different work streams, with Birgit suggesting separate boards for CMIP7 and REF, while others proposed using labels in a single board. Axel highlighted issues with the intake ESGF configuration and download stability, particularly on the DKRZ system, with Bouwe noting that several fixes have been made but aren't fully merged yet. The group agreed on a two-step process for converting NCL to Python recipes, first converting the language while maintaining original datasets, then updating to CMIP7 datasets later.

**CMIP Recipe Management Strategy**

The team discussed how to handle CMIP5 versus CMIP7 recipes in their repository. They agreed that recipes used for specific publications should be relabelled with CMIP7 tags rather than modified, while general-purpose recipes can be updated to support both CMIP6 and CMIP7 data. For more complex recipes like the PERF metrics, they decided to create separate CMIP7 versions rather than modifying the existing ones. The group also discussed archiving older recipes that are no longer actively used, with Axel clarifying that archived recipes would remain accessible in the repository but would be excluded from regular releases.

**CMIP Version Compatibility Discussion**

The team discussed maintaining compatibility between CMIP6 and CMIP7 versions, particularly for diagnostics and recipes. Axel expressed a preference for having one backward-compatible diagnostic version rather than separate versions for different CMIP versions to avoid maintenance complications. Bettina raised concerns about PerfMetrics becoming too complicated when adding CMIP7 support, noting its role in comparing different CMIP versions, and suggested they need to figure out how to make it workable.

**Ocean Diagnostics in ESMValTool**

Romain led a discussion on improving ocean diagnostics in the ESMValTool, highlighting ongoing work by AccessNRI and others to address gaps in ocean evaluation. He proposed coordinating efforts to avoid duplication and discussed challenges such as finding people with time to contribute and managing different ocean grids. Julien mentioned their focus on NEMO-based models and potential collaboration on ocean transport diagnostics, while Romain sought alignment with the general ESMValTool strategic plan. The group agreed on the importance of coordinating efforts and focusing on manageable tasks to extend ocean diagnostic capabilities in the tool.

**ESMValTool Collaboration and Challenges**

Tomas from the University of Bergen expressed interest in contributing to the ESMValTool ocean work, particularly in reviewing and testing, despite limited funding. Romain explained that the main challenge is finding people to review the scientific aspects of the tool, as the technical aspects are manageable. The discussion then focused on the challenges of using ocean diagnostics across different grids, with participants noting that ocean modelers prefer working with their native grid for certain evaluations, making regridding a complex issue. Alistair provided insights into three categories of metrics: native grid calculations for fluxes and integrated quantities, inter-comparisons requiring careful regridding, and plotting preferences for model development purposes.

**Native Grids in ESMValTool Discussion**

The team discussed challenges and potential solutions for working with native grids in ESMValTool, particularly for ocean models. Bouwe suggested creating generic software that could handle multiple grids, while Julien and Jan highlighted the complexity of working with unstructured grids, especially for ocean-specific diagnostics like AMOC calculations. The group identified that while there is currently limited use of ESMValTool in the ocean community, there may be more demand for such tools as CMIP7 data becomes available, especially given the upcoming end of support for the current Nemo-based package.

**ESMValTool CMIP7 Development Priorities**

The team discussed several ESMValTool development priorities, particularly focusing on CMIP7 data compatibility. Jan highlighted the need to combine AuraS5 data files to improve performance, while Birgit agreed to chair the next meeting about evaluation workflows. Key work items identified included updating derived variables for CMIP7, fixing ozone reference data issues, and improving recipe documentation. The group also discussed how to coordinate current work with an upcoming workshop and fast-track papers, with Birgit emphasizing the importance of making ESMValTool easier to use with CMIP7 data for community papers.

## Meeting Summary - CET afternoon

### Nov 25, 2026 01:55 AM Canberra, Melbourne, Sydney

**Quick recap**

This meeting focused on technical updates and evaluation pipeline discussions for ESMValTool. V presented a technical update on Codex preparation for version 2.16, highlighting infrastructure improvements and CMIP7 support progress, though some ESGF data access issues were affecting testing. The team discussed four different evaluation pipeline approaches: Kristi presented the A4D diagnostics tool from CCCMA which uses simple recipe templates for model benchmarking, Manuel demonstrated iconEval for ICON model evaluation with automatic website generation, Emma explained the Climate Model Evaluation Workflow (CMEW) from the Met Office that transitions from bespoke tools to ESMValTool, and Romain described Access NRI's approach supporting Australian climate research through pre-configured ESMValTool environments. The discussions revealed significant overlap in approaches and challenges across different modeling centers, particularly around recipe template management, dataset swapping, and resource requirements for batch processing.

**Next steps**

- Supriyo: Create and post a LinkedIn post about the Cordex CME5 recipe work

- V: Trim and review the ChatGPT-generated summary of technical advancements from 2.15 to 2.16

- V: Add actual links to pull requests in the technical summary presentation

- Manuel: Discuss with Birgit about joining the ESGF Slack channel

- Kristi: Review Manuel's documentation about CMIP7 parametric vertical coordinates to ensure no bounds issues with the hybrid log sigma pressure coordinate implementation

- Emma: Present on CMEW reliable recipe runs

- All participants: Consider posting technical updates and achievements on LinkedIn to better promote the work being done

**Summary**

**ESGF Data Access Issues**

The team discussed technical issues with accessing data from ESGF due to Java vulnerability affecting legacy nodes, with V explaining that CEDA and IPSL systems were experiencing problems. V was scheduled to present a technical update about Codex in preparation for version 2.16, but experienced significant technical difficulties with his laptop during the presentation. The meeting shifted to planning collaborative tasks, with Birgit suggesting either working on derivation scripts or updating CMIP REF recipes to use correct CMIP7 data, though the current data access issues were noted as a challenge.

**Script and Cordex Updates Discussion**

The team discussed script updates needed for derivations, with Axel explaining that changes are required when variable names or MIPS sources change. Liza offered to test specific derivations using their modeling center access to OpenESM data. V returned to the call after technical difficulties and presented a summary of technical advancements since May 2026, highlighting significant work on Cordex, particularly in grids and regriding of data. Supriyo briefly mentioned ongoing work on the Cordex CME5 recipe and ESA for Klima.

**Infrastructure and Data Systems Progress**

The team discussed progress on infrastructure work and data systems, with V providing updates on CMIP7 support and data retrievability improvements. They reviewed ongoing work including I/O system overhauls, object store integration, and Pangeo infrastructure improvements. Looking ahead, the team plans to focus on new data sources, better integration of object stores and cloud-hosted datasets, and developing tools that minimize data transfer requirements.

**Cordex Work Visibility Discussion**

The team discussed the visibility of Cordex work in ESMValCore, with Birgit noting the need to better promote their achievements on LinkedIn. Supriyo agreed to create a LinkedIn post about Cordex cmip 5. Birgit also mentioned submitting a vision paper to AGU Advances, highlighting the need for cloud-based data processing without requiring downloads. V explained that while ESMValTool development has been focused on remote operations for future European projects, integration challenges remain, and the Pixi log file is kept in the repository for reproducibility purposes despite potential conflicts with different branches.

**Pixi Environment Management Issues**

The team discussed issues with the Pixi environment management system, where Manuel explained that problems typically arise from the .pixi directory rather than lock files, and recommended deleting the .pixi directory to resolve issues while preserving the pixi lock file which contains branch-specific environment information. Liza suggested checking out specific branches for different directories as a solution to avoid environment conflicts. The group also briefly discussed challenges with accessing CMIP6 data, with V noting that some nodes like ZSCF2 and 3 are unreliable, and Birgit mentioned the need to discuss ESGF Slack channel access with Manuel.

**Iris Coordinate Reading Fix Update**

Manuel explained that Iris had a long-standing issue reading parametric vertical coordinates in CF-compliant files, particularly affecting CMIP5 and CMIP6 datasets. He described how Iris recently fixed this issue through an optional flag, and a pull request by Bouwe now implements this fix. The main change required is removing custom fixes from the codebase that previously worked around Iris's limitations, as these fixes are no longer needed for CMIP7. Kristi noted that her work on implementing hybrid log sigma pressure coordinates for CanESM6 might need review to ensure compatibility with the new Iris implementation.

**ESMValTool Evaluation Pipeline Discussion**

Birgit led a meeting to discuss different evaluation pipelines for integrating ESMValTool in production simulations, with four approaches being considered. Kristi presented the Analysis for Development (A4D) diagnostics tool used at ECCC, which serves as a wrapper around ESMValTool with a focus on benchmarking to observations using simple, single-variable recipes. The tool creates PDF reports from model runs and supports comparison functions through a SQL database for provenance tracking.

**Interactive Model Diagnostic Tool Presentation**

Kristi presented a tool for building interactive figures that allows users to select specific diagnostics and compare model outputs with reference datasets. The tool, which uses a wrapper class based on ESMValCore, can process both CanESM developmental model runs and published CMIP6 data. The tool is configurable for different time periods and is used as a post-processing step after model simulations are complete, though it doesn't perform real-time monitoring during simulation calculations.

**ICONEVAL Tool Presentation**

Manuel presented ICON EVAL, an evaluation tool for the ICON model used in their department, demonstrating its ability to compare ICON runs with observational products and CMIP models. He explained that the tool automatically creates websites with results across four main categories: atmosphere, ocean, land, and sanity/consistency checks, and can be run with a single command line call. Manuel showed example output websites and plots, including comparisons with ERA5 observations and CMIP models, demonstrating how the tool provides visualizations of various diagnostic variables and model performance.

**Computational Resource Management Discussion**

Kristi asked Manuel about managing computational resources in batch mode using PBS instead of Slurm, and Manuel explained their current approach involves manual configuration through template strings and magic comments to control resource allocation, though it's not fully automated. When asked about reusing outputs from previous runs, Manuel confirmed they currently rerun recipes even with reference datasets like CMIP6, as ESMValTool doesn't support output caching due to its design. V announced that Emma would present about CMEW requirements, and Emma indicated she would present immediately after.

**Climate Model Evaluation Workflow Overview**

Emma presented an overview of the Climate Model Evaluation Workflow (CMEW), explaining how it was developed to transition from bespoke in-house tools like AutoAssess and MarineAssess to ESMValTool. She detailed how CMEW uses the Climate Data Dissemination System (CDDS) to convert PP format model outputs to CMIP-like format required by ESMValTool, and how it currently supports running both ESMValTool recipes and AutoAssess areas through a single workflow. When asked about potential impacts from upcoming changes to modeling infrastructure and hardware, Emma explained that while ESMValTool may eventually work natively with LFRIC data as part of the InezRise project, CDDS will likely still be needed for variable mappings and UM data for CMIP7.

**ESMValTool Configuration Challenges Discussion**

The group discussed challenges with editing dataset configurations in ESMValTool recipes. Emma shared their current approach of modifying YAML files directly, while Kristi suggested converting YAML files to Jinja templates as an alternative method. V introduced a new package called UM5 that maps PP fields into CF-compliant formats without requiring CDDS. Birgit presented Access NRI's evaluation framework in Australia, which supports ESMValTool and other evaluation methods through Jupyter notebooks and a web interface for recipe discovery. The team agreed to schedule further discussions during the workshop to explore potential collaboration opportunities between their different approaches to using ESMValTool.

## Meeting Summary for - CET morning

### Nov 25, 2026 06:56 PM Canberra, Melbourne, Sydney

**Quick recap**

The meeting focused on discussing AI usage in ESMValTool development and evaluation pipelines. Romain presented his work converting NCL scripts to Python using AI assistance, demonstrating how AI can help understand legacy code, test edge cases, and optimize scientific workflows. Bouwe introduced a new AI policy for the project, outlining guidelines for responsible AI usage including requirements for human oversight of AI-generated content and restrictions on automated pull request submissions. The team discussed practical aspects of AI implementation, including concerns about privacy, licensing, and the need for proper documentation of AI-assisted work. The meeting also covered evaluation pipeline developments, with participants sharing their approaches to running ESMValTool recipes for model evaluation across different centers. Bouwe demonstrated a new language server feature that provides intelligent code completion and documentation for ESMValTool recipes in development environments. Romain presented the ESMValTool Studio, a GUI application he developed to help users discover and build recipes more easily, though he noted it's still a prototype. The session concluded with a coding session where participants could seek help with specific technical issues, including questions about Pixi environment management and data configuration.

**Next steps**

- Ranjini: Review the PR for the climate at global warming levels diagnostic and provide feedback on required changes for CMIP7 scenario mapping

- Fuchsi: Send Ranjini a link to the written content for review and approval

- Emma: Open a GitHub discussion space for model evaluation workflows to facilitate collaboration between different groups using ESMValTool

- Bouwe: Continue development of the ESMValTool language server and work on publication once ESMValCore release is ready

- All participants: Continue discussion about evaluation pipelines and resource management in the GitHub discussion space

- All participants: Explore collaboration opportunities for dashboard development and standardization of recipes across different workflows

**Summary**

**AI in ESMValTool Development**

The meeting focused on two main topics: AI usage in ESMValTool development and evaluation pipeline workflows. Romain presented his experience converting NCL scripts to Python using AI tools, demonstrating how AI can help understand legacy code, test edge cases, and optimize scientific workflows. Bouwe then introduced a new AI policy for the project, outlining guidelines for responsible AI usage including requirements for human oversight of AI-generated content and pull requests. The second half of the meeting addressed evaluation pipeline workflows developed by different teams (Canada, Australia, UK, and Germany), with participants discussing resource management challenges and approaches for running ESMValTool recipes on fresh model outputs. The group agreed to create a GitHub space for collaboration and sharing best practices between different pipeline implementations, particularly focusing on simple recipes and potential dashboard standardization.

**ESMValTool Language Server Feature [(#4661](https://github.com/ESMValGroup/ESMValTool/pull/4661))**

Bouwe demonstrated a new language server feature for ESMValTool that provides interactive functionality in code editors like VS Code, including hover information, linked references, automatic completion, and error checking. He showed how the feature can automatically expand glob patterns to find matching datasets and variables, though some functionality is still in development and not yet fully functional. The tool searches ESGF servers using intake configuration settings and can handle derived variables, though local file system searches are excluded for performance reasons.

**ESMValTool Studio GUI Demo**

Romain presented a GUI demo called ESMValTool Studio, which aims to simplify the discovery and use of ESMValTool recipes. The tool provides a gallery of recipes, breaks down YAML files into a pipeline view, and allows users to monitor and manage recipe runs on HPC systems. Bouwe suggested potential integration with the existing overview webpage, while Birgit inquired about modifying recipes for new simulations.

**ESMValTool Studio Feature Updates**

Romain demonstrated a new ESMValTool Studio feature that allows on-the-fly recipe creation and modification, though he noted it's not as efficient as directly editing YAML files once users understand the format. The team discussed moving the studio to the main ESMValTool GitHub organization to improve findability, and Bouwe suggested using AI to enhance recipe documentation and titles. The group addressed Pixie workflow questions, with Bouwe explaining how to switch between different ESMValCore versions and set priorities for data sources in the configuration files.

## Meeting Summary for - CET afternoon

### Nov 26, 2026 01:56 AM Canberra, Melbourne, Sydney

**Quick recap**

The meeting focused on preparing for an expected influx of recipe submissions and reviews related to IPCC AR7, with discussions about how to handle the increased workload and potentially overwhelm current reviewers. The group addressed challenges with data summarization, particularly issues found with ERA5 data that required careful checking for subtle errors like temporal shifts and missing data segments. They also discussed improvements needed for recipe discovery and documentation, with suggestions to make diagnostic information more searchable and to better organize recipe documentation. Emma announced that the next release would start in January due to timing constraints, and the team addressed concerns about the removal of some CMIP6 data from DKRZ storage while confirming that CMIP7 data would still be available for testing.

**Next steps**

- Liza: Open a GitHub discussion thread about IPCC AR7 recipe review process, including March and October deadlines, and create appropriate tags

- Liza: Work with Katja to agree on the specific guidance and timeframes for the AR7 recipe review process

- Birgit: Support Liza in capturing the right messages for the dates in the GitHub discussion thread

- Emma: Start the release process in January, messaging people on open issues and PRs in the 2.16 milestone

- Bouwe: Look into the ProvCore 3.3.0 issue regarding commas in names

- Kristi: Tag Julia Lenhart and Romain in any issue related to ocean diagnostics summarization work to avoid duplication

- Bettina: Open issues for low-hanging fruit improvements on recipe discovery, filters, tags, and useful output

- Manuel: Post a list of the MIPs that DKRZ is removing CMIP6 data from

**Summary**

**AR7 Paper Management Planning**

The meeting began with informal greetings and discussion about recent frequent meetings. Alistair took over as session chair and outlined the agenda, which included discussions on CMIP7, AR7, and recipe discovery, followed by a break and coding session. Liza led a discussion on managing the influx of papers and recipes expected before the AR7 deadline, suggesting a need to triage and distribute review tasks among reviewers to avoid overwhelming the usual code review team.

**IPCC AR7 Submission Preparation**

The team discussed preparing for an expected influx of recipe submissions for IPCC AR7, with a paper submission deadline in March and final acceptance by October. Birgit explained that while some submissions might only require data pre-processing, others will involve new diagnostics using ESMValTool. The group agreed to create a GitHub discussion thread to alert the community about the upcoming deadlines and recruit additional reviewers, with Birgit suggesting they should also establish clear tags for IPCC-related pull requests. Liza indicated that while some submissions might start coming in around March, the bulk of the influx is expected in summer, with the ESMValTool workshop being a key milestone.

**AR7 Labeling and Messaging Guidance**

The team discussed creating guidance about timeframes and messaging for dates, with Liza agreeing to open a thread after 10 a.m. to support Birgit in capturing appropriate messages. Katja raised questions about labeling, noting the existence of an IPCC label and suggesting the need for an AR7-specific label, while also proposing releases early next year and before October. Alistair suggested involving Lisa Bock in discussions about timescales due to her liaison role with the technical support unit, and the group agreed that a specific AR7 tag would be more appropriate than the IPCC tag for certain content.

**AI Usage Policy Discussion**

Bouwe summarized the key points from the morning discussion about AI usage policies, emphasizing that while AI can assist with code generation, humans remain responsible for pull request descriptions and must review their own contributions before seeking others' reviews. Liza inquired about documentation requirements for AI-assisted work on R code conversion, and Alistair confirmed that the policy requires clear attribution statements at the top of pull requests. Kristi raised questions about using AI for data summarization and validation, particularly regarding ERA5 and CMORised data issues, to which Bouwe responded that they are planning to implement more in-memory CMORization and work with Woodpecker for data fixes and CMORization.

**AI Climate Data Automation Tools**

Bouwe presented his work on using AI to automate the summarization of ESA essential climate variables, implementing four different checkers including CMOR, ESMValcore, CF compliance checker, and WCRP plugin for CMIP7 compliance. He demonstrated a repository containing a Woodpecker package plugin that can automatically apply fixes to data and convert units, with plans to integrate this into ESMValCore. Liza shared specific issues they encountered with Era 5 data, including temporal shifts and missing data problems that weren't caught by existing tools, highlighting the need for more comprehensive checking mechanisms.

**ESMValTool Documentation Improvement Discussion**

Bettina highlighted challenges with finding and understanding available recipes and diagnostics in ESMValTool, suggesting improvements to documentation and search functionality. Kristi proposed better organization of documentation with recipe sources, while Bouwe suggested using AI to automatically update documentation across recipes. The group discussed making diagnostics more searchable by extracting information from existing tags and potentially creating a new overview web page. Bettina mentioned that some low-hanging fruit issues would be opened separately, and the discussion served to elevate these concerns for further development.

**Next Release Delay Updates**

Emma announced that the next release will be delayed until January due to timing with the holidays, and she will begin messaging team members about open issues and PRs in the 2.16 milestone soon. The team discussed the removal of certain CMIP6 data from Levante by DKLZ due to storage constraints, with Birgit and Manuel explaining that regular CMIP data remains available and the main challenge is accessing CMIP7 data, which must now be downloaded from other nodes and stored separately. Bouwe noted that the biggest concern for the upcoming release will be the absence of CMIP5 data, which many recipes rely on.

**Data Storage and Compatibility Issues**

The team discussed storage options for data, with Bouwe explaining the scratch storage limitations and potential issues with untested recipes due to data access constraints. During the parallel coding session, V raised a question about ProvCore 3.3.0 compatibility issues with commas in names, which Bouwe agreed to investigate. Kristi inquired about handling ocean diagnostics serialization changes, leading to a discussion about versioning approaches for CMORization scripts, with Bouwe sharing previous discussions about including dataset versions in ESGF naming conventions.

## Meeting Summary for - CET morning

### Nov 26, 2026 05:59 PM Canberra, Melbourne, Sydney

**Quick recap**

The meeting focused on reviewing progress and planning next steps for an ESMValTool overview paper. Birgit presented a draft covering the tool's history, current capabilities, and future directions, noting it had grown to 15 pages of text. The team discussed submitting the paper as a comment piece to NPJ Climate and Atmospheric Science journal, which would provide visibility without full peer review. Julien shared initial sketches for two proposed figures: a 10-year timeline of ESMValTool's development and an "ESMValTool universe" diagram showing the tool's broader ecosystem and community connections. The group agreed to address concerns about the paper's length and focus on the forward-looking vision sections, with particular emphasis on AI and machine learning capabilities, cost management, and the tool's integration into modeling center workflows.

**Next steps**

- Birgit: Go through the text and tighten it to reduce repetition and combine sections where possible

- Birgit: Add reviewer comments as a document in the Overleaf document for team review

- Birgit: Contact Rebecca Herman to add her as a co-author

- Birgit: Reach out to Supriyo about joining the paper or finding someone from BSC to represent the consortium

- Birgit: Open an issue on GitHub for additional suggestions if needed

- Birgit: Brainstorm with Manuel about potentially improving the tool structure figure

- Julien: Add more text and statistics to the timeline figure

- Julien: Work on the "ESMValTool Universe" figure with different shapes intertwining around ESMValTool

- Team members: Review and interact with Julien's figure suggestions in the Overleaf document using suggestion mode

- Team members: Add comments and suggestions for the figures in the "Overview Figures Content" file

- Lisa: Go through the advanced tutorial episodes and replace CMIP6 models with CMIP7 models to update the tutorial

- Lisa: Remove the full conf.yaml file from the tutorial and keep only the relevant parts for editing

- Ranjini: Review the new RST format tutorial and provide feedback to Lisa

- Emma: Follow up with Rob King regarding the LSD uncertainty lesson for the template

- Evgenia: Open a pull request to add her tutorial notebook to the ESMValCore notebooks folder

- Lisa: Update the documentation checklist to include tutorial updates when making code changes

- Lisa: Try to come up with a suggestion for updating the documentation checklist

- Ranjini: Help Lisa with updating the documentation checklist

- Everyone: Update the community repository with PDFs of their slides

- Evgenia: Add her CMIP seminar series tutorial to the website

- Felicity: Put together content for the IPCC webinar scheduled for December 9th

- Bouwe: Provide the example script for working with provenance data to Felicity

- Felicity: Summarize notes and create issues for AI-related recipe improvements

- Emma: Start messaging on issues and PRs for the January release planning

- Team: Discuss ESA for CLIMA training content in the next ISO4KLIMA meeting

- Birgit: Come up with LinkedIn posting guidelines for the team

**Summary**

**ESMValTool Version Development Overview**

Birgit presented a draft overview paper about ESMValTool development from version 1 to version 2, which currently stands at 15 pages of text covering history, current capabilities, challenges, and future directions. She discussed the paper's potential publication in NPJ Climate and Atmospheric Science as a comment piece, which would provide wide visibility without full peer review. The team agreed the paper was too long and needed shorter sections, particularly emphasizing the forward-looking vision and strategy rather than detailed technical descriptions.

**Paper Reduction and Submission Strategy**

The team discussed strategies for shortening their paper, with Bettina suggesting they could reduce the text by about half by eliminating redundant content across sections. They debated whether to split the paper into two separate papers focusing on history versus future-looking content but decided to keep it as one comprehensive paper. The group identified key areas needing expansion, including AI and machine learning components, and addressed reviewer concerns about the tool's complexity and maintenance costs. Birgit proposed submitting the paper to NPJ journal, noting its impact factor of 9.6, despite it not being peer-reviewed, and the team agreed to proceed with this submission path.

**ESMValTool Visualization Planning**

Julien presented initial sketches for two figures to be included in an overview article about ESMValTool. The first figure is a 10-year timeline highlighting key events and achievements, while the second figure shows the "ESMValTool universe" depicting the broader ecosystem including tutorials, documentation, workshops, and community connections. Alistair suggested incorporating elements about complementary tools and community collaboration into the universe figure, though Birgit preferred keeping it ESMValTool-centered without mentioning specific external tools. The group discussed adding a third figure showing consortium member locations worldwide and potentially including a future directions figure, with Axel suggesting this could emphasize important planned projects.

**ESMValTool Paper Improvement Discussion**

The team discussed improvements to an ESMValTool paper, with Axel suggesting care should be taken to avoid a messy timeline presentation and Evgenia proposing to enhance the existing tool structure figure for better clarity, especially for early career researchers. Birgit agreed to brainstorm with Manuel about potential improvements and mentioned she would tighten the text while allowing team members to provide feedback through Overleaf's suggestion mode. The conversation ended with Ranjini suggesting they highlight the holistic nature of their approach compared to domain-specific AI evaluation tools, and Lisa announcing an upcoming user engagement team meeting focused on tutorial updates and webinars.

**Tutorial Updates**

The team discussed updates to documentation and tutorials. They agreed to remove the full conf.yaml file and replace it with a link to the intake ESGF documentation, keeping only the relevant sections for user editing. Lisa reported that basic tutorial episodes have been ported to RST format and are now available in the documentation, with plans to port advanced episodes in the coming month. The group also discussed adding content about Jupyter Notebook usage with ESMValTool, with Evgenia suggesting more detailed coverage of working with ESMValTool in Jupyter environments, and Bouwe noting that some notebooks might only use ESMValCore rather than full ESMValTool.

**ESMValTool Tutorial Development Discussion**

The team discussed creating tutorials for ESMValTool and ESMValCore, focusing on Jupyter notebooks as an alternative format to software carpentry style tutorials. Evgenia highlighted the need to clarify the structure and purpose of notebooks, distinguishing between preprocessing data and running existing recipes. The group agreed to maintain a few carefully selected notebooks in the main repositories to ensure they stay updated, while linking to other useful notebooks without maintaining them. Evgenia was invited to move her notebook to the ESMValCore notebooks folder as a replacement for an existing example.

**Documentation and Tutorial Updates**

The team discussed moving tutorials into the documentation and establishing a timeline for updating advanced episodes. They agreed to target the CLIMA training session in March or April as a deadline for transforming tutorials into documentation. Bouwe introduced a new Woodpecker-based method for data processing that could simplify future episodes, though it's currently tailored for ESA data only. The group addressed concerns about tutorial maintenance, deciding to update contribution guidelines to remind developers to check and update tutorial content when making code changes, with Lisa volunteering to modify the documentation checklist to include this requirement.

**Upcoming Training Sessions Planning**

The team discussed upcoming training sessions, including an IPCC webinar scheduled for December 9th led by Felicity, which will be a one-hour introduction to the ESMValTool and data pre-processing. Felicity presented survey results from IPCC authors planning to use ESMValTool, revealing challenges around data access and CMIP7 data usage, and outlined plans for an upcoming webinar on December 9th focused on providing a general overview rather than detailed tutorials. The team also discussed the importance of addressing provenance requirements for IPCC submissions and the need to include information about processing observational datasets alongside model data.

Ranjini proposed combining the CMORization episode with the LST tutorial in the final ESO4CLIMA tutorial led by DLR, suggesting they could either cover both topics or just focus on CMORization. The team agreed to discuss these options further in the January ISO4CLIMA meeting, and Birgit requested that team members update the community repository with PDFs of their slides and tutorials for tracking purposes.

**Posting and promoting Guidelines**

The team discussed guidelines for posting ESMValTool recipes on LinkedIn, with Birgit agreeing to develop formal guidelines for the user engagement team meeting.

**CMIP7 Data Integration Planning**

The team discussed several key topics including CMIP7 data integration, ocean evaluation recipes, and AI tools for recipe management. Katja highlighted branding suffix issues with CMIP7 data and reported on reviewing multiple recipes, while Emma announced plans for a January release with an early January freeze period. The team also discussed joining GitHub teams for better collaboration, with Bouwe offering to send invites to specific teams, and Emma opened a discussion thread for evaluation pipelines.

**Workshop Format Feedback Discussion**

The group discussed feedback on the recent workshop format, which included sessions across different time zones. Participants noted that while the format was inclusive, it was exhausting and difficult to balance with other commitments. They suggested longer breaks, more dedicated coding time, and better calendar management. The group agreed to use Slack for communication during future workshops, as it has a larger user base than other alternatives like Zoom chat or Gitter. They also discussed plans for the next workshop, which will be held in Germany in spring 2027 at DLR Oberpfaffenhofen.

## Meeting Summary – wrap up

### Nov 27, 2026 12:58 AM Canberra, Melbourne, Sydney

**Quick recap**

This meeting was a follow-up session for the ESMValTool workshop, where participants discussed the format changes and next steps for various workstreams. The group reviewed feedback on the experimental timing changes, with participants from different time zones sharing their experiences, and discussed technical challenges around CMIP7 data storage limitations and the upcoming transition to new HPC systems with reduced capacity. Key updates included progress on tutorial documentation being ported to rich text format, ongoing work on ocean diagnostics coordination, and a discussion about a collaborative paper on ESMValTool's evolution from version 1 to 2 that will be submitted as a comment paper to NPJ Climate and Atmosphere. The team also confirmed plans for the next workshop to be hosted by DLR in March or April 2027, potentially coinciding with the ESO4CLIMA meeting.

**Next steps**

- Birgit: Send workshop photo to Felicity for compilation

- Birgit: Reach out to colleague at CEDA about potential short-term mitigation for CMIP7 data storage

- Birgit: Bring up CMIP7 data storage issue at her institute to explore inter-institute solutions

- Manuel: Merge pull request for derivation function update

- Emma: Continue discussion thread on pipelines that she opened

- Julien: Coordinate with Romain on ocean diagnostic discussions

- Katja: Ask Jan to contact Romain for invite to ocean diagnostic meeting

- Birgit: Send invite to Supriyo again for ESMValTool paper, and invite BSC colleagues if interested

- Axel: Send around doodle poll for Spring Workshop timing in March/April

- Birgit: Go through paper draft and condense/streamline content to reduce length from 15 pages

**Summary**

**Online Workshop Format Feedback**

The team discussed feedback on their recent online workshop format, with participants sharing their experiences across different time zones. Kristi and Liza noted that the later start times (8 AM for Europe) worked better than previous years due to daylight saving time changes in Canada, while Birgit from DLR found the 8 AM start still early but manageable. The group agreed to consider having more breaks between presentation sessions or spreading discussions over four days instead of three to reduce fatigue. They also discussed taking group photos of participants and planned to follow up on next steps for CMIP7 and pipeline updates through existing discussion threads.

**CMIP7 Derivation Pipeline Updates**

The team discussed updating the derivation pipeline for CMIP7 variables, with Manuel explaining that he opened a pull request to pass all facets to the derivation function instead of just the project, which should be merged soon. Birgit raised concerns about CMIP7 data storage issues, noting that DKRZ doesn't provide it yet and the new machine will have 50% less storage. Bouwe clarified that running ESMValTool on GPUs would likely be ineffective since most time is spent on reading small arrays from files rather than computational tasks, making it more data-intensive than compute-intensive.

**Computing and Storage Challenges**

The team discussed challenges with running ESMValTool on current computing infrastructure, particularly regarding GPU and CPU availability. Birgit provided an update on the timeline for new computing resources at DKRZ, noting that Levante will run at reduced capacity (70%) in 2028 before being fully replaced in 2029. The group identified storage constraints as a growing concern, with Bouwe suggesting that streaming CMIP7 data and using ESGF could help address storage issues. Alistair emphasized the need to develop a long-term strategy for mitigating storage constraints and suggested exploring technical solutions and potential inter-institute storage solutions.

**Ocean Evaluation and AI Tools**

The team discussed next steps for ocean evaluation, with Julien taking the lead to coordinate with Romain and potentially open an issue. They agreed to keep Jan updated on ocean-related work and for Katja to ask Jan to contact Romain for a meeting invite. Regarding AI and recipe tools, Alistair noted that while the team had good discussions, they needed someone to make concrete progress or summarize the ideas in an issue.

**ESMValTool Updates and Planning**

The team discussed several key updates and decisions. Birgit reported that tutorials have been ported from Carpentry into rich text format and are now in the documentation, with plans to add more advanced topics before the ESO4Clima meeting in March or April next year. The group also discussed a paper about ESMValTool's evolution from version 1 to 2, which will be submitted as a comment paper to NPJ Climate and Atmosphere journal, with Birgit offering to invite Supriyo and potentially colleagues from BSC to be authors. Finally, it was announced that DLR will host the Spring Workshop in March or April 2027, to be held in conjunction with the ESO4Clima final meeting.
