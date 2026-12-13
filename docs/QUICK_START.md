# Quick Start: Your First Lunacy Plugin in 5 Minutes

This guide will help you create and run your first Lunacy plugin in just a few minutes.

## Prerequisites

- Lunacy installed and running
- **One of:** Node.js 14+, Python 3.6+, or .NET 9 SDK and runtime for the C# example
- Text editor (VS Code, Sublime, etc.)

## Step 1: Create Plugin Directory

In Lunacy, choose **Help → Open App Data Folder** and open or create `Plugins`.
Use the folder you found if it differs from the examples below. Lunacy 16 starts
its local HTTP listener automatically. Test the API after Lunacy loads your plugin in step 4.

Create a subfolder for your plugin:

**Linux:**

```bash
mkdir -p ~/.local/share/Icons8/Lunacy/Plugins/hello-world
cd ~/.local/share/Icons8/Lunacy/Plugins/hello-world
```

**Windows:**

```bash
mkdir %LOCALAPPDATA%\Icons8\Lunacy\Plugins\hello-world
cd %LOCALAPPDATA%\Icons8\Lunacy\Plugins\hello-world
```

**macOS:**

```bash
mkdir -p ~/Library/Application\ Support/Icons8/Lunacy/Plugins/hello-world
cd ~/Library/Application\ Support/Icons8/Lunacy/Plugins/hello-world
```

## Step 2: Create Plugin Configuration

Create a file named `plugin.jsonc` - this is **the same for all languages**:

```jsonc
{
  "id": "hello-world",
  "name": "Hello World",
  "description": "My first Lunacy plugin",
  "version": "1.0.0",
  "commands": [
    {
      "id": "say-hello",
      "name": "Say Hello",
      "executable": "node",          // Change to "python3" or "dotnet" depending on your choice
      "args": ["hello.js"],           // Change to ["hello.py"] or ["run", "--project", "HelloWorld.csproj"]
      "timeoutMs": 5000
    }
  ]
}
```

## Step 3: Write Plugin Code

Choose **one** of the following languages:

### Option A: Node.js Plugin

**Update plugin.jsonc executable section:**

```jsonc
"executable": "node",
"args": ["hello.js"]
```

**Create `hello.js`:**

```javascript
#!/usr/bin/env node

const axios = require('axios');

const API = 'http://localhost:31415';

async function main() {
  try {
    await axios.post(`${API}/showtoast`, {
      text: 'Hello from your first Node.js plugin!',
      iconType: 2,
      priority: 5,
      durationSeconds: 5
    });
    
    console.log('Plugin executed successfully!');
  } catch (error) {
    console.error('Error:', error.message);
  }
}

main();
```

**Create `package.json`:**

```json
{
  "name": "hello-world-plugin",
  "version": "1.0.0",
  "dependencies": {
    "axios": "^1.6.0"
  }
}
```

**Install dependencies:**

```bash
npm install
```

---

### Option B: Python Plugin

**Update plugin.jsonc executable section:**

```jsonc
"executable": "python3",
"args": ["hello.py"]
```

**Create `hello.py`:**

```python
#!/usr/bin/env python3

import requests

API = "http://localhost:31415"

def main():
    try:
        response = requests.post(f"{API}/showtoast", json={
            "text": "Hello from your first Python plugin!",
            "iconType": 2,
            "priority": 5,
            "durationSeconds": 5
        })
        
        print("Plugin executed successfully!")
    except Exception as error:
        print(f"Error: {error}")

if __name__ == "__main__":
    main()
```

**Create `requirements.txt`:**

```txt
requests>=2.31.0
```

**Install dependencies:**

```bash
pip install -r requirements.txt
```

---

### Option C: C# Plugin

**Update plugin.jsonc executable section (for development):**

```jsonc
"executable": "dotnet",
"args": ["run", "--project", "HelloWorld.csproj"],
"timeoutMs": 10000
```

**Create `HelloWorld.csproj`:**

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="System.Net.Http.Json" Version="9.0.0" />
  </ItemGroup>
</Project>
```

**Create `Program.cs`:**

```csharp
using System.Net.Http.Json;
using System.Text.Json.Serialization;

namespace HelloWorld;

public static class Program
{
    private const string API = "http://localhost:31415";

    public static async Task Main(string[] args)
    {
        try
        {
            using var client = new HttpClient();
            
            var toastRequest = new ShowToastRequest
            {
                Text = "Hello from your first C# plugin!",
                IconType = 2,
                Priority = 5,
                DurationSeconds = 5
            };
            
            await client.PostAsJsonAsync($"{API}/showtoast", toastRequest, HelloWorldJsonContext.Default.ShowToastRequest);
            
            Console.WriteLine("Plugin executed successfully!");
        }
        catch (Exception error)
        {
            Console.WriteLine($"Error: {error.Message}");
        }
    }
}

public record ShowToastRequest
{
    [JsonPropertyName("text")]
    public string Text { get; init; } = "";
    
    [JsonPropertyName("iconType")]
    public int IconType { get; init; }
    
    [JsonPropertyName("priority")]
    public int Priority { get; init; }
    
    [JsonPropertyName("durationSeconds")]
    public int DurationSeconds { get; init; }
}

[JsonSourceGenerationOptions(
    PropertyNamingPolicy = JsonKnownNamingPolicy.CamelCase,
    DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull)]
[JsonSerializable(typeof(ShowToastRequest))]
internal sealed partial class HelloWorldJsonContext : JsonSerializerContext
{
}
```

**Production Build (Recommended for Speed):**

Build the Release configuration once to avoid rebuilding it each time you run the plugin.

```bash
# Build release version
dotnet build -c Release
```

Update `plugin.jsonc` to use compiled binary:

```jsonc
{
  "id": "hello-world",
  "name": "Hello World",
  "description": "My first Lunacy plugin",
  "version": "1.0.0",
  "commands": [
    {
      "id": "say-hello",
      "name": "Say Hello",
      "executable": "./bin/Release/net9.0/HelloWorld",
      "args": [],
      "timeoutMs": 5000
    }
  ]
}
```

---

## Step 4: Test Your Plugin

Restart Lunacy to load your plugin and open a test document. Look for **Hello World** in the **Plugins** menu.
If it is missing, check the manifest and folder before running the script.

### Check the local API

Run one of these commands with Lunacy open. Replace 31415 if the
[HTTP port](API_REFERENCE.md#connection-and-response-formats) changed.

```powershell
Invoke-WebRequest -Uri http://localhost:31415/getselected
```

```bash
curl -i http://localhost:31415/getselected
```

HTTP 200 confirms that the route responded, even if the selection is empty.
For HTTP 401, check that Lunacy loaded the plugin. Older builds may still offer
an MCP server checkbox for standalone development.

### Test Directly (Recommended)

Run the command for your chosen language from the plugin directory.

```bash
# For Node.js
node hello.js

# For Python
python3 hello.py

# For C# in development
dotnet run

# For the C# Release build on macOS or Linux
./bin/Release/net9.0/HelloWorld
```

On Windows, use `bin\Release\net9.0\HelloWorld.exe` for the Release build. You should see a toast in Lunacy.

### Test in Lunacy

Choose **Plugins → Hello World → Say Hello**. A toast should appear in Lunacy.

## Success

You've just created your first Lunacy plugin!

## What's Next?

Ready to create more advanced plugins with interactive UI?

Check out the **[UI Plugin Quick Start Guide](./QUICK_START_UI.md)** to learn how to:

- Create interactive UI dialogs with buttons, inputs, and dropdowns
- Listen to WebSocket events from Lunacy
- Build complex features like Smart Duplicate with preset transformations
- Handle user input and apply changes to layers

## Learn More

- [Automation API v2](API_V2_REFERENCE.md) and [worked examples](AUTOMATION_WORKFLOWS.md) for document edits.
- [UI Plugin Quick Start](./QUICK_START_UI.md) - Interactive plugins with UI
- [Plugin Development Guide](./PLUGIN_DEVELOPMENT_GUIDE.md) - Complete guide with all features
- [API Reference](./API_REFERENCE.md) - Full API documentation
- [Examples](../examples/) - Working examples for inspiration

## Troubleshooting

### Plugin doesn't appear in menu

- Check `plugin.jsonc` syntax (use JSON validator)
- Verify file is in correct plugins directory
- Restart Lunacy completely

### "Connection refused" error

- Make sure Lunacy is running
- Confirm that your plugin loaded after restart and check the HTTP port.
- Test API: `curl http://localhost:31415/getselected`

### Script doesn't run

- Test script directly: `node hello.js`, `python3 hello.py`, or `dotnet run`
- Check console output for errors
- Verify dependencies are installed

### No toast appears

- Check Lunacy is in foreground
- Verify API endpoint is correct
- Try with longer `durationSeconds`

## Tips

1. Always test scripts directly first before loading in Lunacy
2. Use meaningful error messages to help debug issues
3. Add logging for debugging
4. Start simple and add features incrementally
5. Check examples when stuck

---

Congratulations! You're now a Lunacy plugin developer!
