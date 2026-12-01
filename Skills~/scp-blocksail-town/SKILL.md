---
name: scp-blocksail-town
description: |
  Blocksail 城鎮建造（3D 地球儀 hglobe.html）：城鎮層（world/hgrid/town/：城與城區的表 towns.json、第 16 層的格子）、地球儀的城鎮編輯模式（?ui=town：新增城與城區、港口城至少一個港區、內陸城、出現／沒了的年份、用筆刷刷範圍、填區域葉、只刷陸地／海、設市中心與港口、存檔），用 tools/htown_check.cjs 自檢（--mutate 1 反向對照），提交與通知；設計正本 HTOWN（城鎮獨立一層、不進區域樹；範圍照格子、載入照檔；城區地形第 23 層、路與建築、街區烘焙、城際路網、特產快照的設計）。舊版 2D 的城鎮（globe.html、world/areas/ 的範圍、world/town.js 生成器、TOWN_TOOLS_*、TOWN_BUILD）只當參考。內容由 `senate cmd skill --arg op=show --arg name=scp-blocksail-town` 印出；設計正本用 `senate cmd doc --arg op=show --arg name=HTOWN` 讀（Blocksail 綁在 senate.local.json 的 linkedProjects）。
  觸發詞：城鎮建造 / 建造城鎮 / 建城 / 城鎮規劃 / 城市建造 / 城市區域 / 城鎮範圍 / 城市範圍 / 城鎮層 / 城鎮編輯模式 / 城區 / 港區 / 內陸城 / 城際道路 / 整地 / 街區 / 中心城區 / 城牆 / 港口城鎮 / 港口 / 棧橋 / 泊位 / 錨地 / 手動配置 / 復刻歷史城市 / htown / town.html / town_plan / blocksail town / scp-blocksail-town
docs:
  - HTOWN_TOOLS
---
