[oiwiki链接](https://oi-wiki.org/search/bidirectional/#meet-in-the-middle)

算法如其名，在普通 dfs 一张图（需搜索部分）时，时间复杂度是 $\mathcal{O}(2^n)$，成指数级增长；但是我们可以把一张图分为两半，分别搜索这两个部分，时间复杂度从而降到 $\mathcal{O}(2^{\frac{n}{2}})$。

它适用于输入数据较小，但还没小到能直接使用暴力搜索的情况。

状压也算是一种搜索吧，相当于都是在枚举每一位的 1/0。

又让我想到了wgc的状压dp求最大团，分为两部分降低时空的方法。感觉其实就是折半搜索。
## [AT_abc402_f [ABC402F] Path to Integer](https://www.luogu.com.cn/problem/AT_abc402_f)
题意大概是从(1, 1)走到(n, n)，使得所经过的数字组成的数模 $m$ 的值最大。注意不要看走眼了，是让余数最大而不是让原数最大，否则就是简单的二维 dp 了。

看到这个数据范围：$n \le 20$，我们会想到状压/搜索，但如此时间复杂度为 $\mathcal{O}(2 ^ {2n - 1})$（关键路径共 $2n - 1$ 个点，每个点可以选择两个方向，相当于一棵满二叉树）。

However，$\mathcal{O}(2^n)$ 是完全可以接受的，我们的搜索需要折半。所以可以把图以对角线为界（这样才平均分，这里我用的是从(1, 1)到(n, n)的对角线）分为两个部分，称为左图和右图。只需要左图的路径通过对角线上相同的点走到右图的路径，就可以拼成一条完整的路径。

回到原题，需要求出模 $m$ 的最大值，我们分类讨论：
1. 如果左图的路径 + 右图的路径小于 m，说明模了跟没模一样，就通过枚举左图路径，找到满足条件的最大的右图路径即可。
2. 如果左图的路径 + 右图的路径大于 m，由于在算路径权值的过程中我们一直在取余 m，所以加起来只会小于 $2m$，对此我们只需要找到最大的右图路径即可。

类似双指针地（题解还有二分做法）枚举左图+右图的路径，再加上最外层循环遍历对角线上的点，相当于枚举了半图的所有路径，总共复杂度应该是 $\mathcal{O}(2^{\frac{n}{2}})$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N = 20;
int n, Mod, cnt0, cnt1, ans;
int a[N + 5][N + 5], p100[N * 2 + 5];
vector<int> c[2][N + 5];
inline void dfs(int tp, int x, int y, int s){
	if(x + y == n + 1){//在对角线上 
		if(tp) s = (s + a[x][y]) % Mod; //固定一张图加对角线 
		c[tp][x].emplace_back(s);
		return;
	}
	s = (s + a[x][y]) % Mod;
	if(tp){
		dfs(tp, x - 1, y, s);
		dfs(tp, x, y - 1, s);
	} 
	else{
		dfs(tp, x + 1, y, s);
		dfs(tp, x, y + 1, s);
	}
} 
signed main(){
	cerr << (1ll << 20); 
	cin >> n >> Mod;
	p100[0] = 1;
	for(int i = 1; i <= 2 * n - 1; ++i){
		p100[i] = p100[i - 1] * 10 % Mod;
	}
	for(int i = 1, tmp; i <= n; ++i){
		for(int j = 1; j <= n; ++j){
			cin >> tmp;
			a[i][j] = tmp * p100[2 * n - i - j] % Mod; //每一个数从起点扩散，指数是固定的 
		}
	}
	dfs(0, 1, 1, 0);//左下图 
	dfs(1, n, n, 0);//右上图
	for(int i = 1; i <= n; ++i){
		sort(c[0][i].begin(), c[0][i].end());
		sort(c[1][i].begin(), c[1][i].end());
	} 
	
	for(int i = 1, k; i <= n; ++i){
		cnt0 = c[0][i].size();
		cnt1 = c[1][i].size();
		k = cnt1 - 1;
		for(int j = 0; j < cnt0; ++j){
			ans = max(ans, (c[0][i][j] + c[1][i][cnt1 - 1]) % Mod);
			for(; k >= 0; --k){
				if(c[0][i][j] + c[1][i][k] < Mod) break; //找到第一个 
			}
			if(k < 0) continue;
			ans = max(ans, c[0][i][j] + c[1][i][k]);
		}
	}
	cout << ans;
	return 0;
}
```
## [P2962 [USACO09NOV] Lights G](https://www.luogu.com.cn/problem/P2962)
传奇 lzy 出的题的简单版本，但她那道题标的是黄，还是太佬了。不过此题确实还挺简单的，不知道为什么评蓝……

题解里有高斯消元、折半搜索甚至随机化，这里只讲折半搜索（*~~因为只会这个~~*）。

每个灯只会被操作一次，即只有0/1两个状态。因为我们最后计算的是每个灯被异或的总次数，异或两次相当于没异或。

灯有开或关两种状态，我们用状压二进制记录状态。虽然 $2^n = 2^{35} = 34359738368$ 不超空间，但是超时间。于是考虑折半，先搜灯的前半部分，再搜后半部分。枚举每个灯是否进行开关操作的状态，和对应结果、开灯个数，存在 map 里。最后如果存在前半部分和后半部分的结果状态互补（相互异或等于总集），那么这就是一个合法答案，把两部分的最小次数加起来即可。

时间复杂度 $\mathcal{O(2^{\frac{n}{2}} \times n)}$。

最后注意 long long 和 1ll 这俩东西。

讲得好抽象 qaq
```cpp
#include<bits/stdc++.h>
using namespace std;
#define LL long long
const int N = 35;
LL a[N + 5];
map<LL, int> mp;
int main(){
	cerr << (1ll << 35);
	int n, m, S1, S2, cnt = 0, ans = INT_MAX;
	LL st, S;
	cin >> n >> m;
	for(int i = 1; i <= n; ++i){
		a[i] = 1ll << i - 1;
	}
	for(int i = 1; i <= m; ++i){
		int u, v;
		cin >> u >> v;
		a[u] |= 1ll << v - 1;
		a[v] |= 1ll << u - 1;
	}
	S = (1ll << n) - 1;
	S1 = (1 << (n >> 1)) - 1;
	S2 = (1 << (n - (n >> 1))) - 1;
	for(int i = 0; i <= S1; ++i){
		cnt = 0;
		st = 0;
		for(int j = 1; j <= (n >> 1); ++j){
			if(1 << j - 1 & i){
				++cnt;
				st ^= a[j];
			}
		}
		if(mp.find(st) == mp.end()){
			mp[st] = cnt;
		}
		else{
			mp[st] = min(mp[st], cnt);
		}
	}
	for(int i = 0; i <= S2; ++i){
		cnt = 0;
		st = 0;
		for(int j = 1; j <= (n - (n >> 1)); ++j){
			if(1 << j - 1 & i){
				++cnt;
				st ^= a[(n >> 1) + j];
			}
		}
		if(mp.find(S ^ st) != mp.end()){
			ans = min(ans, mp[S ^ st] + cnt);
		}
	}
	cout << ans;
	return 0;
}
```