### 위상정렬(Topological sort)
#### 정의
* https://ko.wikipedia.org/wiki/%EC%9C%84%EC%83%81%EC%A0%95%EB%A0%AC
* 위상 정렬(topological sorting)은 유향 그래프의 꼭짓점들(vertex)을 변의 방향을 거스르지 않도록 나열하는 것을 의미한다. 위상정렬을 가장 잘 설명해 줄 수 있는 예로 대학의 선수과목(prerequisite) 구조를 예로 들 수 있다.
* 그래프의 순환이 존재하지 않을 것
#### 요약
* 어떤 일의 순서를 찾는 것
* 선행 순서를 위반하지 않으면서 모든 정점을 순회 한다.
* e.g.) 마린을 생산하는 순서는?
#### 구현
1. 진입 간선이 없는 노드만 선택하여 queue에 넣는다 (선행 노드가 없어야먄 queue에 삽입 가능)
2. pop하면서 나가는 방향의 간선도 같이 제거함

***

### 최소 신장 트리(minimal spanning tree)
#### 정의
* https://en.wikipedia.org/wiki/Minimum_spanning_tree
* minimum weight spanning tree is a subset of the edges of a connected, edge-weighted undirected graph that connects all the vertices together, without any cycles and with the minimum possible total edge weight.
* 그래프의 순환, 방향이 존재하지 않을 것
#### 요약
* 모든 정점을 순회하는 n-1개 간선의 최소 가중치 합을 찾는 것
* 도로 건설, 전기 회로, 통신, 배관
* e.g.) 최소 비용으로 모든 도시를 연결하는 도로를 만듬
#### 구현
* kruskal
1. 간선을 최소 비용 순으로 정렬한다
2. 간선을 선택하면서 순환이 있는지 확인하면서 간선을 하나씩 선택한다. 
* Prim
1. 정점을 선택한다
2. 정점에서 최소 간선을 선택한다
3. 최소 간선과 연결된 정점을 선택한다 (2~3 반복)