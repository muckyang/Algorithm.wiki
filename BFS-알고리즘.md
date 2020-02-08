Breadth-First-Search(너비우선탐색)
 현재위치에서 이동할 수 있는 지점들을 전부 큐에 넣고 

`public static void BFS() {
	int jump = 0;
	while (!que.isEmpty()) {
	int k = que.size() / 2;//x,y좌표를 넣기에 둘로 나누어준다.
		for (int i = 0; i < k; i++) {// 큐.size()/2만큼 반복 (큐가 빌때 까지)
			int x = que.poll();
			int y = que.poll();
			visited[x][y] = true;

			if (x == ex && y == ey) {
				ans = jump;
				return;
			}

			for (int d = 0; d < 8; d++) {
				int ix = x + dx[d];
				int jy = y + dy[d];
				if (ix >= 0 && jy >= 0 && ix < I && jy < I && visited[ix][jy] == false) {
					que.offer(ix);
					que.offer(jy);
					visited[ix][jy] = true;
				}
			}
		}
		jump++;//뎁스하나증가
	}
}
`