#!/usr/bin/env python3
# -*- coding: utf-8 -*-
import json, os, sys
from datetime import datetime, date, timedelta

BASE = os.path.expanduser("~/review/state")
TSV = f"{BASE}/articles.tsv"
STATE = f"{BASE}/state.json"
SITE = "https://donglisuccess.github.io/daily-notes/#/"

# 累计间隔（天），从首次提交起算
GAPS = [1, 2, 4, 7, 15, 30, 60, 120]
DAILY_CAP = 3          # 每日上限
COLD_START_DAYS = 30   # 冷启动摊开窗口

def load():
    arts = []
    with open(TSV, encoding="utf-8") as f:
        for line in f:
            parts = line.rstrip("\n").split("\t")
            if len(parts) != 4:
                continue
            d, src, path, title = parts
            try:
                dt = datetime.fromisoformat(d).date()
            except Exception:
                continue
            arts.append({"date": dt, "src": src, "path": path, "title": title})
    with open(STATE, encoding="utf-8") as f:
        state = json.load(f)
    return arts, state

def url(path):
    # src/pages/运维/Nginx/x.md -> 运维/Nginx/x
    rel = path.split("/", 2)[2] if path.count("/") >= 2 else path
    return SITE + rel[:-3] if rel.endswith(".md") else SITE + rel

def main():
    arts, state = load()
    today = date.today()

    # 冷启动：若存在大量历史积压，把首次提交时间整体平移到近 COLD_START_DAYS 天内
    # 平移基准 = 最早日期映射到 (today - COLD_START_DAYS)
    dates = [a["date"] for a in arts]
    shift = (today - timedelta(days=COLD_START_DAYS)) - min(dates)

    due = []
    for a in arts:
        st = state.get(a["path"], {"round": 0, "done": False})
        if st.get("done"):
            continue
        r = st["round"]
        if r >= len(GAPS):
            continue
        base = a["date"] + shift          # 平移后的锚点
        due_date = base + timedelta(days=GAPS[r])
        if due_date <= today:
            due.append({**a, "round": r, "due": due_date})

    # 排序：先 pages 后 record，同级按到期日越早越前
    due.sort(key=lambda x: (0 if x["src"] == "pages" else 1, x["due"]))
    picked = due[:DAILY_CAP]

    if not picked:
        print("今日无到期复习 🎉")
        return

    lines = [f"📚 今日复习 {len(picked)} 篇\n"]
    for i, a in enumerate(picked, 1):
        tag = "运维/AI/前端" if a["src"] == "pages" else "周记录"
        lines.append(f"{i}. [{tag}] {a['title']}")
        lines.append(f"   第 {a['round']+1} 轮 · 到期 {a['due']}")
        lines.append(f"   {url(a['path'])}\n")
    lines.append("回 1 = 看完了   回 2 = 没看/跳过")
    print("\n".join(lines))

if __name__ == "__main__":
    main()