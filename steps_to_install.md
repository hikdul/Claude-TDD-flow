
# Steps to install


i using this project into my configuration, your adapte for your configuration please.

Enjoy the work!!


## Step by Step

Part 1: Install once per computer

1. Open Claude Code in any folder
claude

2. Add your GitHub repo as a plugin source
/plugin marketplace add hikdul/Claude-TDD-flow

3. Install the plugin
/plugin install tdd-flow@tdd-flow-marketplace
If Claude Code asks for the scope, choose user. That makes the plugin available in every project.

4. Restart Claude Code
/exit
claude

5. Check it works
Type /tdd-flow:. You should see init, new-spec and run.

You can also do steps 2 and 3 from the terminal, without opening Claude Code:
claude plugin marketplace add hikdul/Claude-TDD-flow
claude plugin install tdd-flow@tdd-flow-marketplace

Part 2: Set up each new project

1. Open the project
cd ~/Workspace/<new-project>
claude

2. Create the project config
/tdd-flow:init
This creates .claude/tdd-flow.md, which holds the build and test commands, the folders and the models.

3. Write the project rules
Put the architecture and conventions in AGENTS.md or CLAUDE.md. If you only have AGENTS.md, also create a CLAUDE.md containing:
@AGENTS.md

4. Start working
/tdd-flow:new-spec <feature description>
/tdd-flow:run 001
close

Updating the plugin later

After you push changes to the GitHub repo, run this on each computer and then restart Claude Code:
/plugin marketplace update tdd-flow-marketplace
