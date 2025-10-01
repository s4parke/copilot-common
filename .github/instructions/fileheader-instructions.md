---
applyTo: "**"
description: "File header rules for all files."
---
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
---
applyTo: "**"
description: |
  These rules apply to all files and languages unless overridden by a more specific 
  instructions file. For details, see the main documentation in `.github/copilot-instructions.md`.
---
<!-- prettier-ignore-end -->
<!-- markdownlint-enable -->

# Required File Headers (File Identification)

All source, script, and documentation files MUST begin with a standard header
containing:

- The exact relative file path from the repository root (e.g.,
  `# file: path/to/file.py`)
- A unique GUID that does not change (e.g.,
  `# guid: 123a4567-b8c8-d9e9-f10g-867530974000`)

**Header format varies by language/file type:**

- **Markdown:**
  
  ```markdown
  <!-- file: path/to/file.md -->
  <!-- guid: 123a4567-b8c8-d9e9-f10g-867530974000 -->
  ```

- **Python:**
  
  ```python
  #!/usr/bin/env python3
  # file: path/to/file.py
  # guid: 123a4567-b8c8-d9e9-f10g-867530974000
  ```

- **Go:**
  
  ```go
  // file: path/to/file.go
  // guid: 123a4567-b8c8-d9e9-f10g-867530974000
  ```

- **JavaScript/TypeScript:**
  
  ```javascript
  // file: path/to/file.js
  // guid: 123a4567-b8c8-d9e9-f10g-867530974000
  ```

- **Shell (bash/sh):**
  Header must come after the shebang line.

  ```bash
  #!/bin/bash
  # file: path/to/script.sh
  # guid: 123a4567-b8c8-d9e9-f10g-867530974000
  ```

- **Shell (zsh):**
  Header must come after the shebang line.

  ```bash
  #!/bin/zsh
  # file: path/to/script.sh
  # guid: 123a4567-b8c8-d9e9-f10g-867530974000
  ```

- **CSS:**
  
  ```css
  /* file: path/to/file.css */
  /* guid: 123a4567-b8c8-d9e9-f10g-867530974000 */
  ```

- **R:**

  ```r
  # file: path/to/file.R
  # guid: 123a4567-b8c8-d9e9-f10g-867530974000
  ```

- **PowerShell:**

  ```powershell
  # file: path/to/script.ps1
  # guid: 123a4567-b8c8-d9e9-f10g-867530974000
  ```

- **Kusto:**

  ```kusto
  // file: path/to/query.kql
  // guid: 123a4567-b8c8-d9e9-f10g-867530974000
  ```

- **All other types (text):**

  ```text
  // file: path/to/query.kql
  // guid: 123a4567-b8c8-d9e9-f10g-867530974000
  ```  

**All files must include this header in the correct format for their type.**
