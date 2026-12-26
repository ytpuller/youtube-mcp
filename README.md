<p align="center">
  <a href="https://ytpuller.com"><img src="https://ytpuller.com/icon-512.png" alt="YTPuller logo" width="112" height="112"></a>
</p>

<h1 align="center">YTPuller: YouTube transcript MCP server</h1>

<p align="center">
  Paste a YouTube link into Claude, ChatGPT or another AI assistant and ask about the video.
</p>

<p align="center">
  <a href="https://ytpuller.com"><b>Website</b></a> ·
  <a href="https://ytpuller.com/api-docs/mcp"><b>Documentation</b></a> ·
  <a href="https://ytpuller.com/contact"><b>Contact</b></a>
</p>

<p align="center">
  <a href="https://glama.ai/mcp/connectors/com.ytpuller/youtube"><img src="https://glama.ai/mcp/connectors/com.ytpuller/youtube/badges/score.svg" alt="YTPuller on Glama: grade of the tool definitions and health of the server"></a>
</p>

## Add it to your assistant

| Assistant | Start here |
|---|---|
| Claude and Claude Code | [YTPuller in the Claude directory](https://claude.ai/directory/ytpuller) |
| ChatGPT | [YTPuller in the ChatGPT app directory](https://chatgpt.com/plugins/plugin_asdk_app_6abe57bdd3b88191aaf160103ce781ea) |
| Codex, Cursor and other MCP clients | [Setup guides](https://ytpuller.com/api-docs/mcp) |

The Claude and ChatGPT links are YTPuller's official listings. You sign in to YTPuller once, and lookups use the credits on your account.

The server is hosted, so there is nothing to install. Its address is `https://ytpuller.com/api/v1/mcp`, and the official MCP registry lists it as `com.ytpuller/youtube`.

## What to ask first

- Summarize this YouTube video with timestamps: (paste a link)
- What tags does this video use, and how does its title compare to them? (paste a link)
- Where do viewers rewatch most in this video, and what is said there? (paste a link)

## What your assistant can read

YTPuller reads public YouTube videos and gives your assistant:

- **Transcript**, with timestamps
- **Details**: title, description, tags, chapters and view counts
- **Most Replayed heat map**: the parts viewers watch again
- **Thumbnails**, in every size
- **Playlists**: many videos in one request, up to a set maximum
- **Channels**: a channel's latest or most viewed videos

## Without an assistant

- [ytpuller.com](https://ytpuller.com): paste a link in your browser and get the transcript, tags and thumbnails.
- [REST API](https://ytpuller.com/api-docs): the same data for your own code.

## Documentation

Setup for each assistant, the list of tools and what each call costs are described at [ytpuller.com/api-docs/mcp](https://ytpuller.com/api-docs/mcp), and only there. This repository holds no code. It only points you to the right place.

---

YTPuller is an independent tool. It is not affiliated with, endorsed by or sponsored by YouTube, Google, Anthropic or OpenAI.
