# Changelog
## [2.2.0] - 2026-12-07

### 🚀 Features

- Announce the MCP server of an image to Home Assistant
- Add an MCP endpoint at /mcp (no tools yet)
- Add MCP tools to list, inspect, create, update and delete apps
- Add the MCP tool update_app, based on the form data in PHP
- Protect /mcp with a token and announce the converter to Home Assistant

### 🐛 Bug Fixes

- List date tags like 20261128 after the versions
- Write apparmor.txt only for a custom profile and drop env_vars from config.yaml
- Turn ingress off when the switch is off, also without a web UI
- Answer the web interface only through ingress under Home Assistant

### 🚜 Refactor

- Move app and image logic into services for the UI and the MCP server

