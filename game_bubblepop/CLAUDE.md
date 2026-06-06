# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

bubble pop 게임 프로젝트입니다. 상위 디렉토리(`C:\claude`)의 Claude Code 실습 저장소 일환으로 제작됩니다.

## Running the Project

No build system — open the main HTML file directly in a browser, or serve locally:

```powershell
# Python
python -m http.server 8080

# Node
npx serve .
```

## Architecture

Single-file static frontend (no framework, no bundler). All HTML, CSS, and JavaScript live in one `.html` file with no external dependencies beyond optional CDN assets.
