# Unreal Engine × Claude MCP: Virtual World Generation

An experimental project exploring AI-powered virtual world creation in Unreal Engine 5.5+ using Claude and the Model Context Protocol (MCP).

## 🎯 Core Concept

Use natural language commands with Claude to generate, modify, and control virtual environments in Unreal Engine in real-time. Instead of manually placing objects or coding behaviors, describe what you want and let Claude build it.

## 🛠 Technical Foundation

**Required Components:**
- Unreal Engine 5.5+
- Python 3.12+
- Visual Studio 2022 (C++ Game Dev workload)
- Claude Desktop or Cursor
- [Unreal Engine MCP Server](https://github.com/flopperam/unreal-engine-mcp)

**How It Works:**
The MCP server acts as a bridge between Claude and Unreal Engine, translating natural language commands into Unreal Engine API calls. Claude can spawn objects, create structures, modify properties, and build entire environments through conversational prompts.

## 📹 Tutorial Resources

- **YouTube Tutorial**: [Unreal Engine MCP Setup](https://www.youtube.com/watch?v=ct5dNJC-Hx4)
- **GitHub Repository**: https://github.com/flopperam/unreal-engine-mcp
- **Claude Desktop**: https://claude.ai/download
- **Cursor IDE**: https://cursor.com/home

## 💡 Project Ideas

### 1. **Procedural City Generator**
Build entire urban environments through conversation:
- "Create a downtown district with 20-story buildings in a 10x10 block grid"
- "Add parks every 5 blocks with trees and benches"
- "Generate a highway system connecting the districts"

**Learning Focus:** Procedural generation, urban planning algorithms, spatial organization

---

### 2. **Interactive Storytelling Environments**
Create dynamic scenes that respond to narrative descriptions:
- "Build a haunted mansion with a grand staircase, portraits that follow you, and a hidden library"
- "Transform it into a sunny Victorian garden party"
- "Add weather effects and time-of-day cycling"

**Learning Focus:** Scene composition, environmental storytelling, state management

---

### 3. **Rapid Level Design Prototyping Tool**
Accelerate game level design workflow:
- Natural language level blocking: "Create a first-person shooter arena with cover spots"
- Instant iteration: "Make the center area more open" or "Add verticality with catwalks"
- AI-assisted playtesting feedback integration

**Learning Focus:** Game design patterns, level design principles, iterative development

---

### 4. **Architectural Visualization Assistant**
Generate architectural spaces for visualization:
- "Build a modern open-concept home with floor-to-ceiling windows"
- "Create an office space with collaborative zones and quiet areas"
- "Add interior design elements in mid-century modern style"

**Learning Focus:** Architectural design principles, real-world scale and proportions

---

### 5. **Educational Environment Generator**
Create learning spaces for various subjects:
- **History**: "Build ancient Rome's forum with accurate architecture"
- **Science**: "Create a solar system with accurate orbital mechanics"
- **Geography**: "Generate terrain matching Yosemite Valley topography"

**Learning Focus:** Educational content design, historical/scientific accuracy

---

### 6. **Experimental Game Mechanics Laboratory**
Rapidly prototype and test game concepts:
- "Create a physics playground with ramps, springs, and destructible objects"
- "Build a puzzle room with pressure plates and moving platforms"
- "Generate a stealth level with patrol patterns and hiding spots"

**Learning Focus:** Game mechanics design, rapid prototyping, playtesting

---

### 7. **Virtual Museum Curator**
AI-assisted exhibit design and layout:
- "Design a modern art gallery with proper lighting for paintings"
- "Create a natural history museum wing for dinosaur exhibits"
- "Add interactive displays and information placards"

**Learning Focus:** Exhibition design, spatial flow, information architecture

---

### 8. **Biome & Ecosystem Generator**
Create natural environments with ecological considerations:
- "Generate a Pacific Northwest forest ecosystem"
- "Build a coral reef with appropriate marine life"
- "Create a savanna with seasonal water sources"

**Learning Focus:** Environmental systems, procedural nature generation

---

## 🎮 Recommended Starting Path

Given your hands-on learning approach and documentation preferences:

1. **Simple Structure Generator** - Start with basic building creation to understand the MCP command structure
2. **Modular Level Designer** - Build reusable "chunks" that can be arranged conversationally
3. **Document Everything** - Create your typical detailed README as you learn the MCP commands
4. **Iterate Rapidly** - Use Claude's speed advantage to try many variations quickly

## 🔬 UX Research Integration

Your UX research background opens unique applications:
- Rapidly prototype user flow testing environments
- Create virtual spaces for user journey visualization
- Build environments that test spatial navigation patterns
- Design A/B testing scenarios for spatial interfaces

## ⚠️ Current Limitations

- **Experimental software** - Not production-ready, expect bugs and limitations
- **Learning-focused** - Best for prototyping and experimentation
- **Real-time constraints** - Performance considerations for complex scenes
- **Command language** - Still developing best practices for natural language to engine translation

## 📚 Suggested Documentation Structure

Following your documentation patterns, consider creating:

```
unreal-claude-mcp/
├── README.md (this file)
├── SETUP.md (detailed installation and configuration)
├── COMMANDS.md (library of tested natural language commands)
├── LESSONS_LEARNED.md (what works, what doesn't, and why)
├── PROJECT_IDEAS.md (expanded ideas as you discover capabilities)
├── projects/
│   ├── city-generator/
│   │   └── README.md
│   ├── level-designer/
│   │   └── README.md
│   └── [other projects]/
└── examples/
    ├── basic-commands.md
    └── advanced-techniques.md
```

## 🔮 Future Possibilities

- **HAM Radio Visualization**: Virtual radio propagation modeling combined with your radio interests
- **Flight Pattern Visualization**: Educational content about aviation (connecting to your ADS-B project)
- **UX Testing Environments**: Create virtual testing scenarios for user research
- **Satellite Ground Track Visualization**: Combine with your weather satellite reception interests

## 🚀 Getting Started

### Prerequisites Installation

1. **Unreal Engine 5.5+**
   - [Installation Tutorial](https://www.youtube.com/watch?v=...) (from prerequisite videos)

2. **Visual Studio 2022**
   - Install with C++ Game Development workload
   - [Setup Tutorial](https://www.youtube.com/watch?v=...) (from prerequisite videos)

3. **Python 3.12+**
   - Download from [python.org](https://www.python.org/)
   - Add to PATH during installation

4. **Claude Desktop or Cursor**
   - Claude Desktop: https://claude.ai/download
   - Cursor: https://cursor.com/home

### MCP Installation

1. Clone the repository:
```bash
git clone https://github.com/flopperam/unreal-engine-mcp.git
cd unreal-engine-mcp
```

2. Follow the setup instructions in the repository README

3. Configure the Python server (see `SETUP.md` for detailed steps)

4. Connect Claude Desktop or Cursor to Unreal Engine

## 📝 Example Commands

```
"Build me a medieval castle with towers"
"Create a maze with 10x10 grid"
"Generate a city block with buildings"
"Add trees in a circle around the center"
"Create a mountain range in the background"
```

## 🤝 Community Resources

- **Discord Community**: [Join Discord](https://discord.com/...) (from tutorial video)
- **Original Tutorial Creator**: [@flopperam](https://github.com/flopperam)
- **Support Options**: Patreon, GitHub Sponsors (see video description)

## 📋 Tutorial Video Timestamps

From the [YouTube tutorial](https://www.youtube.com/watch?v=ct5dNJC-Hx4):
- 0:00 - Unreal Engine MCP Overview
- 0:24 - What is a MCP Server for Unreal Engine
- 1:21 - Prerequisite Installs
- 1:58 - Clone the MCP Repo
- 2:28 - Run the MCP Pre-configured Project
- 2:55 - Run the MCP on Existing Project
- 3:18 - Set up UV Python Server
- 4:15 - MCP Automates Building
- 6:20 - Outro + Updates

## 🎓 Learning Philosophy

This project aligns with a hands-on, step-by-step learning approach:
- **Understand the "why"** behind commands and their translations
- **Document discoveries** as you learn the system
- **Build incrementally** rather than attempting complex projects immediately
- **Focus on understanding** the MCP translation layer, not just results

---

**Status**: Planning/Research Phase  
**Next Steps**: Set up development environment and complete prerequisite installations

**Note**: This is experimental software for learning and prototyping - not production-ready yet!
