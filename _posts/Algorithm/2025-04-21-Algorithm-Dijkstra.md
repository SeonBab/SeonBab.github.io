---
layout: single

title: "[Algorithm] 다익스트라(Dijkstra)"

categories:
    - Algorithm
tag: [알고리즘]

date: 2025-04-21
last_modified_at: 2025-10-21

order : 130
---

# 다익스트라

다익스트라(Dijkstra)는 모든 간선의 가중치가 0 이상인 그래프에서 시작 정점으로부터 각 정점까지의 최단 거리를 구하는 알고리즘입니다.

그리디 알고리즘의 일종입니다.  
핵심은 가장 비용이 적은 경로부터 탐색하고, 탐색 과정에서 경로 비용을 업데이트하면서 최단 경로를 찾습니다.

다음과 같이 동작합니다.

1. 시작 정점의 거리를 0으로 설정하고, 나머지 정점은 무한대로 설정
2. 현재 방문하지 않은 정점 중, 최단 거리가 가장 짧은 정점을 선택
3. 그 정점에서 인접한 정점으로의 거리를 계산하고, 더 짧은 경로가 있다면 갱신
4. 도달 가능한 정점을 모두 처리할 때까지 반복. 시작 정점에서 도달할 수 없는 정점의 거리는 무한대로 남습니다.

네비게이션, 경로 탐색, 네트워크 지연 시간 계산 등에 사용됩니다.

![Dijkstra-Animation]({{site.url}}/images/Algorithm/2025-04-21-Algorithm-Dijkstra/Dijkstra-Animation.gif)  
<cite>이미지 제작자: Ibmua, [출처](https://commons.wikimedia.org/wiki/File:Dijkstra_Animation.gif){: target="_blank"}, public domain</cite>
{: .small}

가장 짧은 경로를 탐색하는 과정에서 최소 비용의 정점을 빠르게 선택하는 것인데, 이를 효율적으로 처리하기 위해 힙(우선순위 큐)을 사용합니다.

정점 수를 $V$, 간선 수를 $E$라고 하겠습니다. 매 단계에서 전체 정점을 훑어 최소 거리의 정점을 찾는 방식은 정점 선택에 총 $O(V^2)$이 걸립니다.

아래 구현의 최소 힙에서 가장 작은 항목을 조회하는 연산은 $O(1)$이고, 삽입과 제거는 힙 크기에 대해 로그 시간이 걸립니다. 더 짧은 거리를 발견할 때마다 큐에 새 항목을 넣으므로 같은 정점의 항목이 여러 개 들어갈 수 있습니다. 거리 배열 초기화까지 포함한 전체 시간 복잡도는 $O(V + E \log(E+1))$입니다.

BFS는 가중치가 없거나 모든 간선의 가중치가 동일한 비음수인 그래프에서 최단 거리를 구할 수 있습니다. 가중치가 서로 다른 경우에도 모든 가중치가 0 이상이면 다익스트라를 사용할 수 있습니다.
음수 간선이 있는 그래프에서는 벨만–포드 알고리즘으로 최단 거리를 구하거나 시작 정점에서 도달할 수 있는 음수 사이클을 검출할 수 있습니다.

다익스트라 알고리즘을 잘 설명해주는 EBS의 영상입니다.  
로그인 하면 무료 공개되어 있기 때문에 시청 할 수 있습니다.

[EBS, 링크 소프트웨어 세상 10회](https://www.ebs.co.kr/tv/show?prodId=116896&lectId=10363413&pageNum=4&srchType=0&srchText=&srchYear=&srchMonth=&vodProdId=#none){: target="_blank"}

## 예시

<details>
<summary><h5 style="display: inline;">인접 리스트와 우선순위 큐 사용</h5></summary>
<div markdown="1">

사용자가 지정한 시작 정점에서 각 정점까지의 최단 거리를 구합니다. 정점 번호는 1부터 시작합니다. 정점 수, 간선 수, 가중치는 32비트 정수로 입력받고, 가중치는 0 이상이어야 합니다. 여러 간선의 가중치를 더한 거리는 64비트 정수로 저장합니다.

```cpp
#include <cstddef>
#include <cstdint>
#include <functional>
#include <iostream>
#include <limits>
#include <queue>
#include <utility>
#include <vector>

using namespace std;

// 무한대를 표현하기 위한 상수값 (최단 거리 초기화에 사용)
constexpr int64_t INF = numeric_limits<int64_t>::max();

// 다익스트라 알고리즘 함수
void dijkstra(int32_t start, const vector<vector<pair<int32_t, int32_t>>>& graph,
              vector<int64_t>& dist)
{
    dist.assign(graph.size(), INF);
    dist[start] = 0;          // 시작 정점까지의 거리는 0으로 설정

    // 최소 힙 (거리, 정점 번호)
    using QueueEntry = pair<int64_t, int32_t>;
    priority_queue<QueueEntry, vector<QueueEntry>, greater<>> pq;

    // 시작 정점을 우선순위 큐에 넣음
    pq.push({ 0, start });

    // 우선순위 큐가 빌 때까지 반복
    while (!pq.empty())
    {
        // 현재 가장 가까운 정점을 꺼내 현재 정점까지의 최단 거리와 정점 번호를 저장한다.
        const auto [currentDist, current] = pq.top();
        pq.pop();

        // 이미 더 짧은 거리로 방문한 적이 있으면 스킵
        if (currentDist > dist[current])
        {
            continue;
        }

        // 현재 정점에서 인접한 모든 정점 순회하며 탐색
        for (const auto& [next, weight] : graph[current])
        {
            // 현재 정점까지 거리 + 간선 가중치
            int64_t newDist = currentDist + weight;

            // 더 짧은 경로를 발견한 경우 갱신
            if (newDist < dist[next])
            {
                // 최단 거리를 갱신하고 큐에 넣어 다시 탐색한다.
                dist[next] = newDist;
                pq.push({ newDist, next });
            }
        }
    }
}

int main()
{
    // 사용자로부터 정점 개수, 간선 개수, 시작 정점을 입력 받는다.
    int32_t V, E, start;
    cout << "순서대로 정점 개수, 간선 개수, 시작 정점 입력" << endl;
    if (!(cin >> V >> E >> start) || V < 1 || E < 0 || start < 1 || start > V)
    {
        cerr << "정점 개수, 간선 개수 또는 시작 정점이 올바르지 않습니다." << endl;
        return 1;
    }

    // 그래프 초기화
    vector<vector<pair<int32_t, int32_t>>> graph(static_cast<size_t>(V) + 1);

    cout << "순서대로 출발정점, 도착정점, 가중치 입력" << endl;

    // 간선 정보에 대해 입력 받는다.
    for (int32_t i = 0; i < E; ++i)
    {
        int32_t u, v, w;
        if (!(cin >> u >> v >> w) || u < 1 || u > V || v < 1 || v > V || w < 0)
        {
            cerr << "정점 번호는 1부터 V까지이고, 가중치는 0 이상이어야 합니다." << endl;
            return 1;
        }

        // 방향 그래프로 u -> v, 가중치 w
        graph[u].emplace_back(v, w); 
    }

    // 최단 거리 결과를 저장할 벡터
    vector<int64_t> dist;

    // 다익스트라 알고리즘 실행
    dijkstra(start, graph, dist);

    // 결과 출력
    for (size_t i = 1; i < dist.size(); ++i)
    {
        // 해당 정점에 도달할 수 없는 경우
        if (dist[i] == INF)
        {
            cout << "INF" << endl;
        }
        // 도달 가능한 경우
        else
        {
            cout << dist[i] << endl;
        }
    }
}
```

입력값 예시

```
5 6 1
1 2 2
1 3 3
2 3 4
2 4 5
3 4 6
4 5 1
```

출력 예시

```
0
2
3
7
8
```

</div>
</details>
