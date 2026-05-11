# Part 3: Prompt Preparation

## 3.1.1 Repository Context (beets)
Beets is a Python-based music library manager and metadata tagger designed to help people keep large collections organized and consistent. It focuses on identifying audio files, correcting tags, and maintaining a structured library, while still being flexible for different workflows. The project targets users who care about accurate music metadata and who want a reliable way to manage thousands of tracks, such as hobbyist collectors, DJs, archivists, or developers building music-related tools. The core model is a library with items and albums, and the CLI is the primary way to ingest and manage collections. A key part of the design is its plugin system, which allows optional features to be added without bloating the core. That pattern shows up in the user-facing tools as well: beets offers a suite of commands for importing, editing, and querying music data, with plugins extending those capabilities for specific sources or workflows. This repository sits in the domain of media library management, specifically focusing on metadata quality, organization, and automation for music files. The software does not aim to be a full media player. Instead, it provides infrastructure for cleaning and structuring collections so other players or tools can use them. The documentation emphasizes data correctness, metadata sources, and extensibility, which aligns with the real-world problems of inconsistent tags, duplicate entries, and varied file formats that appear in music libraries.

## 3.1.2 Pull Request Description (beets #3509)
This PR introduces a new plugin that generates Fish shell tab-completion scripts for the beet CLI. The change adds a fish subcommand, which writes a beet.fish completion file, and it includes options to control what gets generated. The core behavior is to gather Beets core commands and plugin commands, collect their help text, and emit Fish complete rules so users can tab-complete commands, flags, and query fields. The PR also provides optional completion for field values when the user passes --extravalues, which allows value suggestions like artist names or genres. The output location is configurable through a --output option, so users can place the completion file anywhere instead of relying on the default Fish directory. Documentation is included to explain how to enable the plugin, generate the file, and refresh completions after plugin changes. Before this PR, Fish users had no native completion support from Beets; they had to manually type commands or rely on incomplete external scripts. After the PR, Fish users can generate a current completion file that reflects their enabled plugins and library fields, making the CLI easier to explore and use. The change is self-contained: it introduces a plugin module and adds documentation, without altering core import or library behavior.

## 3.1.3 Acceptance Criteria
-  When the fish plugin is enabled and beet fish is run, the system should generate a Fish completion file that includes core commands, plugin commands, and option flags.
-  When beet fish is run with -f/--noFields, the generated file should omit album and track field name completions.
-  When beet fish is run with -e/--extravalues, the generated file should include value completions for the specified fields.
-  When -o/--output is provided, the completion file should be written to that path, and required directories should be created if missing.
-  The documentation should describe how to enable the plugin, generate the completion file, and refresh it after plugin changes.

## 3.1.4 Edge Cases
- The output path contains directories that do not exist; the plugin should create them and still write the file. [beets/beetsplug/fish.py](beets/beetsplug/fish.py#L105-L109)
- Users request extra values for fields with large or high-cardinality data (e.g., many artists), which can make the completion file large and slow to load; the feature should remain opt-in. [beets/beetsplug/fish.py](beets/beetsplug/fish.py#L159-L177) [beets/docs/plugins/fish.rst](beets/docs/plugins/fish.rst#L42-L52)
- Commands or fields containing special characters should be escaped so Fish completion rules remain valid. [beets/beetsplug/fish.py](beets/beetsplug/fish.py#L141-L145)

## 3.1.5 Initial Prompt
You are working in the beets repository, a Python music library manager with a CLI and a plugin system. Implement the changes described for PR #3509: add a Fish shell completion plugin so users can generate a tab-completion file for the beet command. The plugin should register a fish subcommand and generate a Fish completion script that includes core commands, plugin commands, and option flags. The script should also include album and track field name completions by default, and optionally include field value completions when requested by the user.

Use the existing plugin structure and follow the patterns in the codebase. The new plugin should collect commands and their help text, enumerate album and item fields, and format Fish complete rules. It should support these CLI flags: -f/--noFields to omit field name completions, -e/--extravalues to include value completions for specific fields, and -o/--output to choose a custom output path. When writing the file, expand the output path, create the parent directory if needed, and write the generated script. Ensure that special command names are escaped to avoid invalid Fish syntax. Provide documentation for enabling and using the plugin, including where the output file is written and how to refresh it after enabling/disabling plugins.

Acceptance criteria:
- The fish plugin produces a valid Fish completion file that includes commands and options.
- --noFields removes album/track field name completions.
- --extravalues adds value completions for the selected fields.
- --output writes to the requested path and creates missing directories.
- Documentation explains enablement, usage, and refresh behavior.

Edge cases to handle:
- Non-existent output directories.
- Very large field value lists; keep the feature opt-in and do not generate values unless requested.
- Special characters in command names, such as ?, should be escaped.

Files to update or create:
- Add the Fish plugin implementation in [beets/beetsplug/fish.py](beets/beetsplug/fish.py#L16-L138).
- Add user documentation in [beets/docs/plugins/fish.rst](beets/docs/plugins/fish.rst#L1-L56).
- Ensure the plugin is discoverable in the plugin list if needed (see the plugin index for placement). [beets/docs/plugins/index.rst](beets/docs/plugins/index.rst#L60-L120)

Testing requirements:
- There are no existing automated tests for Fish completions; perform a manual sanity check by running beet fish and verifying that a completion file is generated and contains command and option entries. If you add tests, place them in the test suite and run python -m pytest.
