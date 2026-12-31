# GroupedRecyclerViewAdapter 使用说明（速查笔记）

> 忘记用法的时候看这份文档就够了。

---

## 一、核心思想（先看这个）

**RecyclerView 本身只会看到一个"扁平的列表"，它不认识"分组"。**

`GroupedRecyclerViewAdapter` 的作用：把你脑子里的"分组结构"，在内部**悄悄展开（拍平）成一条长列表**，再把每个位置的请求"翻译"回你的分组数据。

### 展开示意

假设有 2 个组：

```
组 0（广东省）
  ├─ 头部：「广东省」标题
  ├─ 子项：广州市
  ├─ 子项：深圳市
  └─ 尾部：「共 2 个城市」

组 1（湖南省）
  ├─ 头部：「湖南省」标题
  ├─ 子项：长沙市
  └─ 尾部：「共 1 个城市」
```

Adapter 内部把它拍成一条线性列表（RecyclerView 实际看到的）：

```
位置 0 → 组0 的 Header
位置 1 → 组0 的 Child[0]
位置 2 → 组0 的 Child[1]
位置 3 → 组0 的 Footer
位置 4 → 组1 的 Header
位置 5 → 组1 的 Child[0]
位置 6 → 组1 的 Footer
```

**每组内部展开顺序固定为：Header → Children → Footer**，任何一环都可以没有。

---

## 二、方法分两大类

| 类别 | 方法 | 作用 |
|---|---|---|
| 描述数据结构 | `getGroupCount` / `getChildrenCount` / `hasHeader` / `hasFooter` | 回答"有几个组、每组几个孩子、有没有头尾" |
| 三种角色的样式 | `getXxxViewType` / `getXxxLayout` / `onBindXxxViewHolder` | 回答"每种东西长什么样、怎么填数据" |

每个角色（Header / Child / Footer）的套路完全一样，都是四步：

```
① 有没有（hasXxx）
     ↓
② 是哪种类型（getXxxViewType）
     ↓
③ 类型对应哪个布局（getXxxLayout）—— 只在创建模板时调用
     ↓
④ 绑数据（onBindXxxViewHolder）—— 每次回到屏幕都会调用
```

---

## 三、方法逐个说明

### 1. getGroupCount()

**一共多少个组。**

```java
@Override
public int getGroupCount() {
    return mGroups.size();
}
```

### 2. getChildrenCount(int groupPosi)

**第 groupPosi 个组**里有多少个子项。
⚠️ 参数是"组下标"，不是 RecyclerView 的位置。

```java
@Override
public int getChildrenCount(int groupPosi) {
    return mGroups.get(groupPosi).getChildren().size();
    // 组没有子项时返回 0 即可，不会崩溃
}
```

### 3. hasHeader(int groupPosition) / hasFooter(int groupPosition)

决定第 groupPosi 个组**要不要**在展开时插入 Header / Footer。
返回 false 的组，展开结果里就没有这个环节（不占一行）。

```java
@Override
public boolean hasHeader(int groupPosition) {
    return true;   // 每个组都有标题头
}

@Override
public boolean hasFooter(int groupPosition) {
    return true;
}
```

### 4. Header 三件套

```java
// ② 头部用什么类型。只有一种头部样式时恒返回 0
@Override
public int getHeaderViewType(int groupPosition) {
    return 0;
}

// ③ 类型 → 布局文件。RecyclerView 建模板时用，只在创建时调用
@Override
public int getHeaderLayout(int viewType) {
    return R.layout.item_group_header;
}

// ④ 填数据。把"组下标"的数据绑到 holder 上
@Override
public void onBindHeaderViewHolder(BaseViewHolder holder, int groupPosition) {
    GroupEntity group = mGroups.get(groupPosition);
    holder.setText(R.id.tv_title, group.getTitle());
}
```

### 5. Footer 两件套

```java
@Override
public int getFooterLayout(int viewType) {
    return R.layout.item_group_footer;
}

@Override
public void onBindFooterViewHolder(BaseViewHolder holder, int groupPosition) {
    holder.setText(R.id.tv_count, mGroups.get(groupPosition).getChildren().size() + " 项");
}
```

### 6. Child 三件套（比 Header 多一个 viewType 方法）

```java
// 子项用什么类型 —— 比如"普通联系人"和"VIP联系人"用不同布局
@Override
public int getChildViewType(int groupPosition, int childPosition) {
    ChildEntity child = mGroups.get(groupPosition).getChildren().get(childPosition);
    return child.isVip() ? 1 : 0;
}

@Override
public int getChildLayout(int viewType) {
    return viewType == 1 ? R.layout.item_child_vip : R.layout.item_child_normal;
}

@Override
public void onBindChildViewHolder(BaseViewHolder holder, int groupPosition, int childPosition) {
    ChildEntity child = mGroups.get(groupPosition).getChildren().get(childPosition);
    holder.setText(R.id.tv_name, child.getName());
}
```

---

## 四、关键理解点（易混淆，重点看）

### 1. 参数全部是"组坐标"，不是 RecyclerView 位置

`groupPosition`、`childPosition` 都是相对你的**分组数据**的下标。
"扁平位置 → (组, 子项)"的换算是库内部做的，**你不用管**。

### 2. viewType 在三个角色里是"各自独立"的

- `getHeaderLayout(viewType)` 收到的，只可能是你在 `getHeaderViewType()` 里返回过的值
- Child 和 Footer 同理
- 所以只需保证"同一种角色内部"类型值不冲突，**不用**和别的角色错开

### 3. `getXxxLayout` 和 `onBindXxxViewHolder` 的调用时机不同

| 方法 | 调用时机 |
|---|---|
| `getXxxLayout` | 只在需要"新建模板"时调用，缓存复用后不会重复调用 |
| `onBindXxxViewHolder` | 每次该条目滚回屏幕都会调用（复用时重新绑数据） |

### 4. 什么时候需要 viewType？

一种角色只有一种长相 → `getXxxViewType` 恒返回同一个值（如 0）。
同角色多种长相（如普通项 / 置顶项）→ 返回不同类型值，在 `getXxxLayout` 里分别映射布局。

---

## 五、完整调用链示例

RecyclerView 要显示"位置 4"（组1 的 Header）时的流程：

```
RecyclerView 要显示位置 4（组1 的 Header）
   ↓ 库内部换算：位置 4 → 第 1 组 的 Header
   ↓ 问你：hasHeader(1)？            → true
   ↓ 问你：getHeaderViewType(1)？    → 0
   ↓ 无缓存，问 getHeaderLayout(0)？ → R.layout.item_group_header，创建 holder
   ↓ 调用 onBindHeaderViewHolder(holder, 1)  ← 你在这里填数据
```

---

## 六、一句话总结

> **你负责回答：有几个组、每组几个孩子、有没有头尾、每种东西长什么样、怎么填数据。
> 库负责：把这一切拍平成线性列表，并处理位置换算和 ViewHolder 复用。**

---

## 七、最小可用模板（直接抄）

```java
public class MyGroupedAdapter extends GroupedRecyclerViewAdapter {

    private final List<GroupEntity> mGroups;

    public MyGroupedAdapter(Context context, List<GroupEntity> groups) {
        super(context);
        mGroups = groups;
    }

    @Override
    public int getGroupCount() {
        return mGroups.size();
    }

    @Override
    public int getChildrenCount(int groupPosi) {
        return mGroups.get(groupPosi).getChildren().size();
    }

    @Override
    public boolean hasHeader(int groupPosition) {
        return true;
    }

    @Override
    public boolean hasFooter(int groupPosition) {
        return false;
    }

    @Override
    public int getHeaderViewType(int groupPosition) {
        return 0;
    }

    @Override
    public int getHeaderLayout(int viewType) {
        return R.layout.item_group_header;
    }

    @Override
    public void onBindHeaderViewHolder(BaseViewHolder holder, int groupPosition) {
        holder.setText(R.id.tv_title, mGroups.get(groupPosition).getTitle());
    }

    @Override
    public int getChildViewType(int groupPosition, int childPosition) {
        return 0;
    }

    @Override
    public int getChildLayout(int viewType) {
        return R.layout.item_child;
    }

    @Override
    public void onBindChildViewHolder(BaseViewHolder holder, int groupPosition, int childPosition) {
        ChildEntity child = mGroups.get(groupPosition).getChildren().get(childPosition);
        holder.setText(R.id.tv_name, child.getName());
    }

    @Override
    public int getFooterLayout(int viewType) {
        return R.layout.item_group_footer; // hasFooter 返回 false 时不会被用到
    }

    @Override
    public void onBindFooterViewHolder(BaseViewHolder holder, int groupPosition) {
    }
}
```

> 注意：`getFooterLayout` / `onBindFooterViewHolder` 是抽象方法必须重写，
> 但只要 `hasFooter` 返回 false，它们就不会被真正调用。
