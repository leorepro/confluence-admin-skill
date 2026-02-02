# confluence-admin-skill

A Claude skill for Confluence administration that helps administrators automatically retrieve Confluence space lists, query user and group information, manage space permissions, and reduce manual effort while improving admin efficiency.

## Features

- **Query Confluence Spaces** - List all spaces with details (name, key, type, status)
- **Space Permissions Management** - Query and manage space-level permissions
- **User/Group Information** - List user and group permissions across multiple spaces
- **Pagination Handling** - Automatically handles cursor-based pagination for complete data retrieval
- **Atlassian Cloud Integration** - Works with Atlassian Cloud authentication via MCP

## Prerequisites

- Atlassian account connected via MCP or browser authentication
- `read:space:confluence` permission on your Confluence instance
- Claude Desktop app installed on your computer

## Installation

### Installing the Skill in Claude Desktop App

1. **Locate the skill file**

   The packaged skill is available as `confluence-admin.skill` in this repository.

2. **Find your Claude Desktop skills directory**

   - **macOS**: `~/Library/Application Support/Claude/skills/`
   - **Windows**: `%APPDATA%\Claude\skills\`
   - **Linux**: `~/.config/Claude/skills/`

3. **Copy the skill file**

   Copy `confluence-admin.skill` to the skills directory:

   ```bash
   # macOS
   cp confluence-admin.skill ~/Library/Application\ Support/Claude/skills/

   # Linux
   cp confluence-admin.skill ~/.config/Claude/skills/
   ```

   On Windows, copy the file using File Explorer to `%APPDATA%\Claude\skills\`

4. **Restart Claude Desktop**

   Close and reopen the Claude Desktop app to load the new skill.

5. **Verify installation**

   The skill will be activated when you mention keywords like:
   - "Confluence"
   - "Space permissions"
   - "Confluence users/groups"
   - "Space management"

### Manual Installation (From Source)

If you want to install from source or modify the skill:

1. Clone this repository:
   ```bash
   git clone https://github.com/your-org/confluence-admin-skill.git
   ```

2. The skill source is in the `confluence-admin/` directory with this structure:
   ```
   confluence-admin/
   ├── SKILL.md              # Skill definition and workflows
   ├── references/
   │   └── api_reference.md  # Confluence REST API v2 reference
   ├── scripts/
   │   └── example.py        # Example scripts
   └── assets/
       └── example_asset.txt
   ```

3. To create a new `.skill` package, zip the `confluence-admin/` directory:
   ```bash
   cd confluence-admin
   zip -r ../confluence-admin.skill .
   ```

## Usage

### Quick Start

1. **Get your Cloud ID**

   Use the MCP tool `getAccessibleAtlassianResources` to retrieve your Atlassian Cloud ID.

2. **Query all Spaces**

   Ask Claude: "List all Confluence spaces in my organization"

3. **Query Space Permissions**

   Ask Claude: "Show me the permissions for the TEAM-A space"

### Supported Workflows

| Workflow | Description |
|----------|-------------|
| **List Spaces** | Query all Confluence spaces with name, key, type, and status |
| **Space Permissions** | Get complete permissions for a specific space with full pagination |
| **Batch Permissions** | Query permissions across multiple spaces with group name mapping |

### Example Prompts

- "List all Confluence spaces"
- "What permissions does the Engineering space have?"
- "Show me all users and groups with access to the HR space"
- "Generate a permissions report for all spaces"

## API Reference

The skill uses the Confluence REST API v2:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/wiki/api/v2/spaces` | List all spaces |
| GET | `/wiki/api/v2/spaces/{id}` | Get specific space details |
| GET | `/wiki/api/v2/spaces/{id}/permissions` | Get space permissions |
| GET | `/wiki/rest/api/group` | Get all groups (for name mapping) |

For detailed API documentation, see `confluence-admin/references/api_reference.md`.

## Known Limitations

1. **App permissions not included** - API doesn't return App-type permissions (Chat Notifications, Microsoft Teams, etc.). Check Confluence UI for these.

2. **Pagination required** - Default API response is 25 items per page. The skill handles `_links.next` automatically.

3. **Group ID mapping** - Permissions API returns Group IDs only. The skill queries `/wiki/rest/api/group` to map IDs to names.

## Troubleshooting

### Cloud ID Unauthorized Error
Re-run `getAccessibleAtlassianResources` to get the latest Cloud ID.

### Incomplete Permission Data
Ensure pagination is fully traversed. The skill checks all `_links.next` until no more pages remain.

### Cannot Get Group Names
The skill uses `/wiki/rest/api/group` to build a Group ID to name mapping table.

## Project Structure

```
confluence-admin-skill/
├── README.md                    # This file
├── confluence-admin.skill       # Packaged skill (ready to install)
└── confluence-admin/            # Skill source
    ├── SKILL.md                 # Skill definition
    ├── references/
    │   └── api_reference.md     # API documentation
    ├── scripts/
    │   └── example.py
    └── assets/
        └── example_asset.txt
```

## License

See LICENSE file for details.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.
