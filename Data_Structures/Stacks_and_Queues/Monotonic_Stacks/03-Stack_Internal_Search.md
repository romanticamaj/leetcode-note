# 單調棧：Invariant 設計與邊界結算 (Boundary Finalization) 心法

技巧摘要：Monotonic Stack + Boundary Finalization + Contribution Counting

## 🧠 核心思路：先問 pop 能確定什麼

**用 invariant 保存尚未確定的資訊；當新元素讓邊界確定時，pop 並結算。**

單調性是讓待處理元素有序、能從頂端依序結算的工具。設計時先問「元素正在等什麼事件？事件發生後，哪些資訊就確定了？」再推導比較條件與單調方向。

新元素若直接入棧會違反單調性，就先 pop 舊元素。這不只是在恢復排序：在邊界類題目中，**pop 的觸發條件本身，就是右界已確定的證據**。計算則使用另一組已證明的性質，例如左界關係與端點選擇數。

本篇延伸 [搜尋空間轉換](02-Search_Space_Conversion.md)：從記錄下一個更大／更小的位置，進一步使用 pop 後的棧頂完成 `left–mid–right` 計算。它適用於邊界與貢獻類問題，不代表所有單調棧題目都使用同一個結算公式。

## 🧩 設計流程：等待事件 → Invariant → 結算

以「每個元素作為子陣列最大值的貢獻」為例：

| 設計問題 | 本例的答案 |
| --- | --- |
| 元素等待什麼？ | 右邊第一個嚴格更大的值 |
| 何時可以結算？ | `nums[right] > nums[st.top()]`，或掃描結束 |
| 如何依序觸發？ | 值由棧底到棧頂 non-increasing |
| 需要保留什麼？ | index；比較時取值，計數時取距離 |
| pop 後還能知道什麼？ | 新棧頂是左邊最近的大於等於自己的位置 |
| 用什麼算答案？ | 元素值 × 左端點選擇數 × 右端點選擇數 |

### 三個互相配合的 invariant

1. **位置順序**：棧中 index 嚴格遞增，保留由左到右的相對位置。
2. **值的順序**：對應值 non-increasing，較小的待處理元素在頂端，遇更大值時可以連續 pop。
3. **待結算語意**：每個留在棧內的 index，尚未遇到右邊嚴格更大的值；遇到時即可永久結算，不必再放回。

對 `mid` 而言，若更早已有嚴格更大的值，它早已被 pop；因此目前觸發 pop 的位置就是第一個右界。pop 後的新棧頂則提供左側最近的大於等於邊界。

## 左右界確定後，另外推導計數公式

固定 `mid`，設 pop 後的棧頂為 `left`，目前掃描位置為 `right`。兩個邊界皆不包含：

```text
left < 起點 <= mid <= 終點 < right
左端點選擇：(left, mid]  → mid - left 個
右端點選擇：[mid, right) → right - mid 個
```

左右端點獨立選擇，所以子陣列數是 `(mid - left) * (right - mid)`。

**兩邊都包含 mid，是分別選起點、終點；不是把陣列分成兩段，不需要讓其中一邊少算 mid。**

例如 `[1,3,2,4]`：讀到 `4`，先 pop `2`，再 pop `3`。對 index `1` 的 `3`，`left=-1`、`right=3`，因此有 `2 × 2 = 4` 個子陣列：`[3]`、`[1,3]`、`[3,2]`、`[1,3,2]`。

### 相等值也要有歸屬規則

只在遇到嚴格更大值時 pop，會把相等值留在 stack。此時左界是 **大於等於**，右界是 **嚴格大於**，跨越相等最大值的子陣列歸給其中最左者。

例如 `[3,3]`，尾端結算時，右邊的 `3` 負責 1 個，左邊的 `3` 負責 2 個，整段不會被重複計算。**兩側的嚴格性必須配合，不能各自隨意選擇。**

## C++ 範例：最大值貢獻結算

```cpp
#include <stack>
#include <vector>

long long sumOfSubarrayMaximums(const std::vector<int>& nums) {
    const int n = static_cast<int>(nums.size());
    std::stack<int> st;
    long long total = 0;

    for (int right = 0; right <= n; ++right) {
        // right == n：結算剩餘元素；短路判斷避免讀取 nums[n]。
        while (!st.empty() &&
               (right == n || nums[st.top()] < nums[right])) {
            const int mid = st.top();
            st.pop();
            const int left = st.empty() ? -1 : st.top();
            total += 1LL * nums[mid] * (mid - left) * (right - mid);
        }
        if (right < n) st.push(right);
    }
    return total;
}
```

求最小值時，等待事件改為嚴格更小值，對應 non-decreasing stack；端點選擇數的推導相同。數值與結果須能容納於 `long long`。

## ⚠️ 常見陷阱

- **只背單調方向**：先說明 pop 為何代表資訊確定，再推導維持什麼順序。
- **比較值與 index**：stack 存 index，應比較 `nums[st.top()]`。
- **pop 後為空就跳過**：貢獻計數可用 `left=-1` 延伸到開頭；是否需要實際左牆，取決於題目。
- **套錯公式**：`right-left-1` 是排除兩個邊界後的區間寬度；`(mid-left)*(right-mid)` 是端點組合數。先寫合法範圍，不能互換。
- **用 `max(count, 1)` 補 off-by-one**：固定包含 mid 的起終點各至少一種，正確區間公式自然會算到自己。
- **依賴極值 sentinel**：若輸入可等於 sentinel，嚴格比較不會清棧；尾端直接強制結算較清楚。
- **相等值重複歸屬**：說清楚左界與右界各包含哪種大小關係，再確認每個子陣列恰好歸給一個代表。

## ⏱️ 複雜度

每個 index 入棧、出棧各一次，所有 pop 合計 O(n)；時間 O(n)、輔助空間 O(n)。

## ✅ 檢查清單與面試話術

- [ ] stack 裡的元素還在等待什麼？
- [ ] 新元素為何是第一個符合條件的右界？
- [ ] pop 後的頂端代表哪一種左界？為空怎麼辦？
- [ ] 相等值歸給誰？掃描結束如何結算？
- [ ] 公式是在算區間寬度，還是左右端點的選擇數？

> 我先定義元素等待的右界條件，再用單調性維護待處理 index。觸發 pop 時右界確定，pop 後的棧頂提供左界；最後依合法端點範圍推導貢獻，而不是只為了恢復單調性而刪除元素。
