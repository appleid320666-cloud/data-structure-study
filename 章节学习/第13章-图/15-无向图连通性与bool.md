# 无向图连通性与 bool

[题目与答案 PDF](../../output/pdf/算法设计-无向图连通性Connected.pdf) · [学习记录](../../chapters/13-graph/sessions/2026-12-26-connected-bool.md)

## 题目

给定一个非空无向图 G，请编写函数 bool Connected(void)，判断并返回 G 是否连通。若连通，返回 true，否则返回 false。 练习采用全局邻接矩阵，顶点从 0 到 n−1，1 ≤ n ≤ 100。有边填 1，无边填 0。边为 (0,1)、(0,2)、(1,2)、(3,4)，按编号递增检查邻居。再加入 (2,3)，比较两次结果和最坏耗时。

## 读懂函数

C11 先包含 `<stdbool.h>`，就可以使用 bool、true、false。C++ 内置这三者。bool 描述返回值的类型，Connected 是函数名，括号里的 void 表示不传参数。这里直接读取题目已给的全局图 G。 函数体前面的 bool 决定要交回一个真假值。调用时写 Connected() 即可。返回值不会自动显示到屏幕上。

## 思路与实际 C11 代码

从顶点 0 做一次深度优先搜索（DFS）。若有顶点未被访问，则它和 0 之间没有路径。若全部访问过，任意两点都能经 0 相通，因为无向图中的路径可以反向走。 以下为核心片段，调用方已填好 G。

~~~c
#include <stdbool.h>
#define MAXV 100
typedef struct {
    int n;                 // 顶点数
    int a[MAXV][MAXV];     // 邻接矩阵
} Graph;
Graph G;                   // 题目已给定，调用前已建好

void DFS(int u, bool visited[]) {
    visited[u] = true;     // 先标记，避免沿无向边走回头路
    for (int v = 0; v < G.n; ++v)
        if (G.a[u][v] && !visited[v])
            DFS(v, visited);
}

bool Connected(void) {
    bool visited[MAXV] = {false};
    DFS(0, visited);       // 只从 0 出发，不另选起点
    for (int i = 0; i < G.n; ++i)
        if (!visited[i])
            return false;  // 有顶点从 0 到不了
    return true;           // 所有顶点都检查完了
}
~~~

- visited 是每个顶点一格的布尔标记表。初始化时每格都为 false。递归收到同一数组的首地址，写入标记后，其余调用也能看见。
- G.a[u][v] 表示矩阵中第 u 行第 v 列。它非零且 v 还没有访问过时，才从 u 继续走到 v。访问 0 时先把 visited[0] 置为真。到 1 后，虽然有边回到 0，但 !visited[0] 为假，只继续到 2。递归返回后，0 也不会再去访问 2。
- !visited[i] 读作“顶点 i 还没访问过”。原图只走到 0、1、2，检查到 i = 3 时就返回 false。加边后重新清空标记，依次访问 0、1、2、3、4，返回 true。
- 只从 0 启动一次。若又从 3 启动，两个分量就都会被标记，反而看不出原图不连通。return true 必须放在检查循环结束之后。

最坏访问 n 行，每行 n 个位置，时间 O(n²)。若只到达 k 个顶点，扫描 k 行。标记数组固定预留 100 格，递归栈最深 n 层。输入矩阵的存储另计。

## 换成邻接表

[一页题解](../../output/pdf/算法设计-无向图连通性-邻接表.pdf)。非空无向图 G 已用邻接表存储，顶点编号为 0 至 n−1，1 ≤ n ≤ 100。请写出 bool Connected(void)，判断 G 是否连通。各链按邻居编号递增排列。

~~~text
G.first[0] → [1] → [2] → NULL
G.first[1] → [0] → [2] → NULL
G.first[2] → [0] → [1] → NULL
G.first[3] → [4] → NULL
G.first[4] → [3] → NULL
~~~

这里用首指针数组，每个顶点对应一条链。方括号中的值是邻居编号。第一行说明 0 有两个邻居 1 和 2，链上的箭头表示指针。以下为完整的核心片段，假设调用方已建好图。

~~~c
#include <stdbool.h>
#include <stddef.h>
#define MAXV 100

typedef struct ArcNode {
    int adjvex;              // 邻居的顶点编号
    struct ArcNode *next;    // 同一条链的下一个边结点
} ArcNode;

typedef struct {
    int n;
    ArcNode *first[MAXV];    // 每个顶点的首个边结点地址
} Graph;
Graph G;

void DFS(int u, bool visited[]) {
    visited[u] = true;
    ArcNode *p = G.first[u];
    while (p != NULL) {
        int v = p->adjvex;
        if (!visited[v])
            DFS(v, visited);
        p = p->next;         // 无论是否递归都要向后走
    }
}

bool Connected(void) {
    bool visited[MAXV] = {false};
    DFS(0, visited);         // 只从一个起点出发
    for (int i = 0; i < G.n; ++i)
        if (!visited[i])
            return false;
    return true;
}
~~~

访问 0 时，p 指向第一格，p->adjvex 读出 1。递归进入 1 时，新调用从 G.first[1] 开始。等它返回，原调用的 p 仍指着第一格。执行 p = p->next 才移到第二格，此时 2 已访问，直接跳过。

- `ArcNode *p = G.first[u];` 将第一条邻接记录的地址复制给 p。
- `int v = p->adjvex;` 读取邻居编号。只要已到达这条记录，就知道有边，无需再查矩阵。
- `p = p->next;` 将 p 移到同一条链的下一条记录。即使邻居已经访问，也必须前进，否则循环会停在原地。这里移动的是局部指针，图中的首指针不变。

从 0 一次 DFS 只能到达 0、1、2，故返回 false。加入边 (2,3) 时，2 和 3 的链里各加一个指向对方的邻接项。再从 0 出发可访问全部顶点，返回 true。

设有 n 个顶点、e 条无向边。全部链共 2e 个边结点，最坏时间 O(n + e)，标记和递归栈合计辅助空间 O(n)。
