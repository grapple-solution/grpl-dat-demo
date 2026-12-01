<script lang="ts">
  import GeneratedSearch from "./GeneratedSearch.svelte";
  import { catalogueAiChat } from "./aiDrilldownConfig";
  import { adminModuleCss, themeVariables } from "./gruimTheme";
</script>

<!-- gruim v1's AI-Chat takes no css prop: the theme variables reach it from this wrapper.
     gruim2's takes `css` and sets its own colour tokens on its container, so it gets the theme there. -->
<div style={themeVariables}>

<GeneratedSearch
  title="Chat with the catalogue"
  description="Ask questions about the DAT vehicle catalogue. The AI looks the answers up through the read-only vehicle drilldown."
  load={() => import("AppCache/AI-Chat")}
  props={{
    // MCP server, guidelines and the settings panel come from
    // `ai-chat.catalogue` in the cache-layer gruim config (chart/values.yaml);
    // the provider API key stays the user's own, in their browser
    aiChat: catalogueAiChat,
    css: adminModuleCss,
  }}
/>
</div>
