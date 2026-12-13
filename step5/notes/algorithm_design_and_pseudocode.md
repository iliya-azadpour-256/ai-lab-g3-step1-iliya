# سند طراحی و شبه‌کد الگوریتم اصلی، گام پنجم
**نویسنده:** ایلیا آزادپور (نماینده گروه و مسئول طراحی سیستم)  
**پروژه:** سیستم مسیریاب هوشمند شهری (`City Router on 2D Grid`)

---

<div dir="rtl">

### ۱. معماری و شبه‌کد طراحی پیش از پیاده‌سازی (`Pseudocode`)
در گام پنجم طراحی دو مرحله‌ای با هیوریستیک منهتن و پیش‌بینی اولیه بن‌بست تدوین شد:

```text
ALGORITHM DesignTrafficRouter(grid, traffic, START, GOAL, heuristic_fn, weight=1.0):
    pq <- PriorityQueue([(weight * heuristic_fn(START, GOAL), 0, START)])
    g_best <- {START: 0}
    came_from <- {START: None}
    explored <- set()

    WHILE pq is not empty:
        (f, g, node) <- pop_min(pq)
        IF node IN explored: CONTINUE
        explored.add(node)
        IF node == GOAL:
            RETURN rebuild_path(came_from, GOAL), g, len(explored)
        FOR nxt IN four_neighbors(grid, node):
            cand_g <- g + traffic[nxt]
            IF cand_g < g_best.get(nxt, INF):
                g_best[nxt] <- cand_g
                came_from[nxt] <- node
                push(pq, (cand_g + weight * heuristic_fn(nxt, GOAL), cand_g, nxt))
    RETURN None, INF, len(explored)
```

### ۲. دستاورد مقایسه طراحی هیوریستیک و چالش `Precision@3`
- **مقایسه ۴ طراحی جستجو (`129` نقشه):** `BFS` (`109.71` گره، `70.04` هزینه)، `Dijkstra` (`108.18` گره، `59.67`)، `A* Euclidean` (`101.64` گره، `59.67`)، **`A* Manhattan w=1.0`** (`100.43` گره، `59.67` = **`14.81%` صرفه‌جویی هزینه**) و `Weighted A* w=1.5` (`91.36` گره = **`16.72%` کاهش گره**).
- **چالش `Precision@3` در `lab5`:** در ارزیابی روی همه غذاهای دیده‌نشده (`Full-Unrated Top-3`)، فیلتر مشارکتی کیفیت ۳ پیشنهاد نخست را از `0.250` به **`0.319`** و در معیار نرمال‌شده روی آیتم‌های پنهان (`P@<=3`) از `0.618` به **`0.646`** ارتقا داد.

</div>
