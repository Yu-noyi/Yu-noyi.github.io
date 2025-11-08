***此帖始于2025.1.12，用于记录刷题历程***  

## 日志：  
2025.1.12 创建了此帖  
2025年寒假 补题解  
2025.4~2025.6 为了进度暂停  
2025.7.2 决心拾回此习惯  
2025.7.5 搬到博客园，但主阵地还是洛谷
2025.7.14 把各种祭奠搬过来了  
2025.9.26 严肃决定不再写成长记录，因为时间顺序不如算法分类。从此只会更新总结记录和祭典，是否更新成长记录视情况而定。
## 祭典
2025.4.2 洛谷打卡一百天祭  
2025.6.2 [第一道黑题祭](https://www.luogu.com.cn/record/219238465)  
2025.6.17 [差一点最优解](https://www.luogu.com.cn/record/list?pid=P3694&orderBy=1&status=&page=1)  
2025.6.30 [第一道独立一遍AC概率状压dp（虽然还有点迷惑）](https://www.luogu.com.cn/problem/CF16E)，[vj提交记录](https://vjudge.net/contest/692764#status//O/0/)  
2025.7.14 橙名祭  
2025.8.18 [独立做出dp+前缀和优化+滚动数组优化祭](https://junior.local.cwoi.com.cn:8443/submission/68a29ee5944ef000134531e4)  
2025.8.18 降绿祭  
2025.9.4 [独立写出线段树优化dp并一遍ac（绿题）](https://vjudge.net/contest/722086#status//F/0/)  
2025.9.6 洛谷打卡 200 天祭 
2025.9.7 开始停课祭（自己找cjx停的hhh）  
2025.9.16 CSDN默认收藏夹100篇文章祭  
2025.9.17 vjudge 莫名奇妙上洛谷互助贡献榜了。“感谢您的帮助！世界因您而温暖。”
![](https://cdn.luogu.com.cn/upload/image_hosting/k78qhxmg.png)  
2025.9.23 [基本上独立AC紫题祭](https://www.luogu.com.cn/record/236653340)  
2025.9.26 100道绿题祭
2025.10.13 再次回橙名祭
## 总结记录：
- 2025.1.16 multimap的遍历  
- 2025.1.18 算时间空间的代码  
- 请自行开栈空间：```-std=c++14 -Wl,--stack,512000000```
- 2025.3.8 一些优化时间的小方法。
- 差分约束一定要注意相邻的隐含条件、建立超级源点。可用于判断不等式是否成立。当最短路等于最长路时（即各条路径长相等），差分约束变为有约束的路径长问题。
- 能不能达到问题：取模整除 -> 区间滑动：滑动窗口、双指针、前缀和等 -> 搜索 -> 背包 -> 并查集判断是否连通 -> 同余最短路 -> dp
- multiset 中，```erase(*pos)```是删除当前值的所有，```erase(pos)```才是删除当前位置。
- 2025.3.8 P4878 优化时间的小方法（快读注意异或的括号，尽量不写 register）。
- 2025.3.23 Tarjan 后就算是超级源点也要 col[0]。
- 无符号型长整型 unsigned 相关没有负数，只能表示非负数。如果作自减运算减到负数，会自动变成 18446744073709551615，所以不能用```for(unsigned long long i=LogN;i>=0;--i)```！！
- 请把所有的最大值最小值改成```LONG_LONG_MAX```和```LONG_LONG_MIN```，或者把 inf 设置成 ```~0ull>>1```。
- STL 容器的 size 返回的类型是无符号的，在使用前一定要强转成 int 或 long long 或其它，以保证减法操作不会出错。
- 关于树节点的儿子数量问题，```son[i] = e[i].size() - 1;```，特别地，根节点```son[根节点] = e[根节点].size()```，即根节点不用减 1。
- 慎用 cout！！！如果要用，一定要在前面加上```cout.setf(ios::fixed, ios::floatfield);```，注意是 setf 不是 self，否则有概率输出科学计数法而挂掉，具体请搜“cout 格式化输出控制”。
- 起点相关 -> 入度为 0，终点相关 -> 出度为 0。
- 至少添加几条边使得图连通？缩点后，入度为 0 和出度为 0 的点数最大值，如果只有一个连通块则输出 0。
- 排列问题有时候可以转化成“走格子”问题，即先……再……，从而转化成 dp。
- j -= lowbit(j)括号里是 j 而不是 i！！！j = (j - 1) & i 才是 i！！！
- 当数据庞大时，请注意特判 $2 ^ {64}$ 时输出字符串 ULLONG_MAX + 1 的值，位运算要用1ull，必要时把位运算分为两步：$2 ^ n = 2 ^ {n - 1} + 2 ^ {n - 1}$，但这种运算还要注意 n - 1 不能小于 0。
- 整数 but 需要精度的除法少打括号，多打 1.0 *。
- 多组数据注意memset，若样例只有一组，复制一遍看两次是否输出相同。
- 注意取模！！注意取模！！注意取模！！不要忘记题目要求的取模！！
- 勤写 return。所有的子任务完成都要写 return。
- 当看到题目漏看的要求时，倒回去检查每一处是否需要这个要求。
- 注意用来调试的代码要注释掉，必要时用cerr输出。
- 任何区间问题都可以用类似扫描线思想/差分/前缀和，必要时离散化，设计值域比大小的问题用树状数组、线段树，可用优先队列、集合等动态维护端点等。
- 让你满足多个条件时，无法用直接或常规使用 dp、贪心、二分，可以尝试 n 维偏序，即在满足第一个条件的情况下，怎么满足第二个条件……这其实是贪心的一种（我认为）n维偏序，一维排序，二维树状数组，三维 分治 Or 树状数组套平衡树……（源于网络）
- 当有很多个满足条件，需要一个给当前，剩下的服务下一个时，可以考虑把满足条件的存进另一个东西，然后再在那个东西里考虑限制（如最大最小值），从 $n^2$ 次优化到 $2n$ 次。（详见2025.7.6 P7913）
- 凡是取模题遇到减法记得加模数再取模！！！
- 当要统计某个数出现次数为偶数次时，可以考虑状压+异或，注意不能直接异或因为可能有101 ^ 1 ^ 100 = 0 的情况（2025.7.8 CF855E）
- 数位 dp 可以全局记忆化，但是遇到最大数限制“top”不能记忆化，因为这个 top 只对当前数有用。
- 判断数 a 是不是数 b 的倍数，且数 a 巨大或未知，可以对 a 逐位判断，每次 * 10 + i，再取余 b，如果最后的余数是 0 说明 a 就是 b 的倍数。
- 当有两个变量，且答案依托于这两个变量时，可以枚举一个变量，对另一个变量进行处理。这也是动区间的处理方法，先固定一个端点，处理另一个端点。
- 并查集在一定程度上可以代替 map 的查询键值是否出现过，甚至时间复杂度更优。
- 当你一个数组 id 的大小顺序依托于 a 数组的大小，但是又想保留 a 数组的原顺序，可以直接自定义排序规则：```bool cmp(int i, int j){return a[i] < a[j];}```然后```sort(id + 1, id + 1 + n, cmp);```。
- 并查集可以判断连通性，区间也算连通块。
- 求一个式子（特别是多变量）的最大最小值，且毫无思路时，可以从分析每个变量的单调性入手，其实就是分析函数的性质。
- 树状数组以值域统计个数，也可以以值域统计排序后的前缀和，无需另起下标。
- 不要直接和.size()作比较，特别是负数，包括作减法！！因为它是无符号型整数，一定要先拿个变量存。因为当无符号整数与有符号整数做比较时，程序默认把符号位看作数值，所以负号被看出了最高位的1，从而出现错误！！
- dp确定状态看变量，转移思考可以通过什么转移？i的定义？j的定义？再写转移方程。
- unsigned long long 的乘法取模速度比 long long 快，但也只是一点点。
- （P9753）类似字符匹配、相同字符合并抵消等题目可以联想到括号匹配，$\mathcal{O}(n^3)$ 区间dp，$\mathcal{O}(n^2)$ 栈（数组手写栈更快），$\mathcal{O}(n)$或再乘一个字符集用类似kmp的思想，[例子](https://www.luogu.com.cn/problem/P9753)。
- 当推不出来式子的时候可以尝试递推地想，如果我知道了nxt/las[i]怎么推nxt/las[i+1]……详见kmp的next数组推导。
- 有两两合并之类的，都可以表示成一个二叉树，合并次数就是它的深度。
- dp的分类讨论最好以定义的状态为大分类项分类讨论。如定义dp[i][j]为左端点i右端点j，那么分类讨论就可以为“左端点是...，右端点是...”。一切都以转移方便为主，可以有重复、包含关系。
- 当问题的是两个相互独立的区间合并，可以用断点，l[i]表示以i为左端点最长满足条件区间，r[i]表示以i为右端点，答案就是l[i]+r[i]。
- 求某个端点的最长延伸，可以先把总体的最长延伸求出来，再递推。以上两点出自[P4555](https://www.luogu.com.cn/problem/P4555)。
- 马拉车千万不要忘了r数组表示的是最大长度，也就是说合法答案可能包含在最大回文串里，需要单独判断。如：[双倍回文](https://www.luogu.com.cn/problem/P4287)、[最长双回文串](https://www.luogu.com.cn/problem/P4555)。
- 求排名一定要看好是从大到小还是从小到大，是K大还是K小，不要默认是从小到大！！！！
- 如果需要两维，即 $n^2$ 地计算，可以尝试把两维分开算，达到 $2n$ 地计算。
- 想快速求子树和 -> 对树上每个点作 dfs 序，子树对应 $[dfn_u, dfn_u + sz_u - 1]$ 这个区间。$sz_i$ 表示子树大小。然后用单点修改区间查询的数据结构即可。（AT_abc406_f [ABC406F]）
- 权值线段树注意左右端点相等的情况（即叶子节点）可能有超过条件的数量满足条件，需要判断。
- 需要改变某个变量对应原数组的值是，记得引用！！！
- memset(-0x3f)和-0x3f3f3f3f的值不一样
- y0、y1、yn、j0、j1、jn 不能写，会 CE。[详见此](https://www.zhihu.com/question/52901649)。不写c++14会报错。
- 线段树下推直接判断```lz[rt]!=0```，因为懒标记可能为负。
- 离散化注意数组开大一点别 RE！！！
- 树状数组等求前缀和的注意数据范围要不要开long long！！！
- 动态求第 k 大用线段树，动态求中位数用对顶堆（大根堆+小根堆）。求第 k 小的数用分治，也可以用 ```nth_element(a + 1, a + 1 + k, a + 1 + n, cmp());```，详见[P1923 【深基9.例4】求第 k 小的数](https://www.luogu.com.cn/problem/P1923)。
- 归并排序求逆序对，快速排序求第 k 大。
- 当本地运行出现：
```
  --------------------------------
Failed to execute "C:\Users\Administrator\Desktop\未命名1.exe":
Error 0: 操作成功完成。
```
时，可能是空间爆了，把数组开小一点。也有可能是[这些](https://blog.csdn.net/weixin_45048331/article/details/108918156)原因。
- 卡常小技巧在[此](https://www.luogu.com.cn/discuss/1133902)。
- 线段树开longlong，记得检查Query函数的Ans等变量有没有开longlong！！！


---
## 2025.1.12
### [P5877 棋盘游戏](https://www.luogu.com.cn/problem/P5877)  
第一眼bfs，第二眼二维并查集  
把一个连通块加在一个集合里即可  
注意数组大小  

```cpp
#include<bits/stdc++.h>
using namespace std;
int mp[505][505],dx[4]={-1,1,0,0},dy[4]={0,0,-1,1},pre[250505];
int f(int x){
	if(x==pre[x]){
		return x;
	}
	else{
		return pre[x]=f(pre[x]);
	}
}
int join(int x,int y,int cnt){
	int fx=f(x),fy=f(y);
	if(fx!=fy){
		cnt--;//注意这里，当且仅当不同集合才自减
		pre[fx]=fy;
	}
	return cnt;
}
int main(){
	int n,m,cnt=0;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n*n+n;i++){
		pre[i]=i;
	}
	for(int i=1;i<=m;i++){
		int c,x,y;
		scanf("%d%d%d",&c,&x,&y);
		if(c==0){
			mp[x][y]=1;
		}
		else{
			mp[x][y]=2;
		}
		cnt++; 
		for(int i=0;i<4;i++){
			int nx=x+dx[i],ny=y+dy[i];
			if(nx<1 || ny>n || ny<1 || nx>n) continue;
			if(mp[x][y]==mp[nx][ny]){
				cnt=join(x*n+y,nx*n+ny,cnt);
			}
		}
		printf("%d\n",cnt);
	}
	return 0;
} 
```

### [P1892 团伙](https://www.luogu.com.cn/problem/P1892)  
敌人就是加反集作为桥梁

```cpp
#include<bits/stdc++.h>
using namespace std;
int pre[2005];
int f(int x){
	if(x==pre[x]) return x;
	else return pre[x]=f(pre[x]);
}
void join(int x,int y){
	int fx=f(x),fy=f(y);
	if(fx!=fy){
		pre[fx]=fy;
	}
}
int main(){
	int n,m,cnt=0;
	cin>>n>>m;
	for(int i=1;i<=2*n;i++){
		pre[i]=i;
	}
	for(int i=1;i<=m;i++){
		char x;
		int a,b;
		cin>>x>>a>>b;
		if(x=='F'){
			join(a,b);
		}
		else{
			join(a+n,b);
			join(b+n,a);
		}
	}
	for(int i=1;i<=n;i++){
		if(i==pre[i]){
			cnt++;
		}
	}
	cout<<cnt;
	return 0;
} 
```

### [P1601 A+B Problem（高精）](https://www.luogu.com.cn/problem/P1601)  
想好好练习一下高精度，看吧，这道橙题都做了好久我服了  

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int a[1005],cnt;
};
int ans[1005];
node r(){
	string s;
	cin>>s;
	node t;
	t.cnt=s.size(); 
	for(int i=0;i<t.cnt;i++){
		t.a[i+1]=s[i]-48;
	}
	return t;
}
int main(){
	node a=r(),b=r();
	int num=0;
	for(int i=a.cnt,j=b.cnt;max(i,j)>=1;i--,j--){
		if(i<=0){
			ans[++num]+=b.a[j];
		}
		else if(j<=0){
			ans[++num]+=a.a[i];
		}
		else ans[++num]+=a.a[i]+b.a[j];
		if(ans[num]>=10){
			ans[num+1]+=ans[num]/10;
			ans[num]-=10;
		//	cout<<num<<' '<<ans[num]<<endl;
		}
	}
	if(ans[num+1]!=0) num++;
	for(int i=num;i>=1;i--){
		cout<<ans[i];
	}
	return 0;
}
```

---
## 2025.1.16
今天在补题，这么简单的题我居然花了两个小时，我哭。。。  

### [STL double](https://junior.local.cwoi.com.cn:8443/training/K027/problem/F)  
multimap的应用，和map差不多，但是要注意一下对应一个key值的所有值的遍历：

```cpp
//方式1
     int k;
     multimap<string,int>::iterator m;
     m = m_map.find(s);
     for(k = 0; k != m_map.count(s); k++,m++)
         cout<<m->first<<"--"<<m->second<<endl;
//方式2
     multimap<string,int>::iterator beg,end;
     beg = m_map.lower_bound(s1);
     end = m_map.upper_bound(s1);
     for(m = beg; m != end; m++)
         cout<<m->first<<"--"<<m->second<<endl;
//方式3
     beg = m_map.equal_range(s).first;
     end = m_map.equal_range(s).second;
     for(m = beg; m != end; m++)
     cout<<m->first<<"--"<<m->second<<endl;

```
贴一下这道题代码：

```cpp
#include<bits/stdc++.h>
using namespace std;

int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	multimap<string,int> mp;
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		string s;
		int x;
		cin>>s>>x;
		mp.emplace(s,x);
	}
	int q;
	cin>>q;
	while(q--){
		string s;
		cin>>s;
		auto beg=mp.lower_bound(s),end=mp.upper_bound(s);
		for(auto m=beg;m!=end;m++){
			cout<<m->second<<'\n';
		}
	}
	return 0;
} 
```

### [STL2 windows](https://junior.local.cwoi.com.cn:8443/training/K027/problem/G)  
root用的deque，有点绕，这里介绍两个函数：  
min_element和max_element，  
$ O(n) $ 相当于循环一遍数组找最大值和最小值，具体看代码  

```cpp
#include <bits/stdc++.h>
using namespace std;
int a[1000005];
int main(){
    int n,k;
    cin>>n>>k;
    for(int i=1;i<=n;i++){
    	cin>>a[i];
	}
	for(int i=1;i<=n-k+1;i++){
		cout<<*min_element(a+i,a+i+k)<<' ';
	}
	cout<<endl;
	for(int i=1;i<=n-k+1;i++){
		cout<<*max_element(a+i,a+i+k)<<' ';
	}
    return 0;
}
```

### [STL2 advertisement](https://junior.local.cwoi.com.cn:8443/training/K027/problem/H)  
root还是用的deque，这里就要赞赏hjy的双指针代码了，简洁明了，贴一下他的：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,a[100005],l,r,ans;
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<=n;i++){//枚举高度 
		l=i-1,r=i+1;//双指针
		while(a[l]>=a[i]&&l)l--;
		while(a[r]>=a[i]&&r<=n)r++;
		ans=max(ans,(r-l-1)*a[i]); 
	}
	cout<<ans;
	return 0;
}
```

### [STL2 最大全1子矩阵](https://junior.local.cwoi.com.cn:8443/training/K027/problem/I)  
可以打一个星号，这道题是上一道题的变式，饶是现在的我也不会做，看不出来。root用的栈，再次赞美双指针和hjy代码！

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,a[1005][1005],cnt,mx;
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cnt=0;
		for(int j=1;j<=m;j++){
			cin>>a[i][j];
			if(a[i][j]==0){
				cnt=0;
			}else{
				a[i][j]=++cnt;
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(a[i][j]==0)continue;
			int u=i-1;
			int d=i+1;
			while(a[u][j]>=a[i][j])u--;
			while(a[d][j]>=a[i][j])d++;
			mx=max(mx,(d-u-1)*a[i][j]);
		}
	}
	cout<<mx;
	return 0;
}

```
### [STL2 懒羊羊吃草](https://junior.local.cwoi.com.cn:8443/training/K027/problem/J)  
multiset的运用。
查了之后发现，居然有unordered_set这种东西，感觉很没用，但是存在即合理吧……  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

signed main(){
	multiset<int> s;
	int T;
	cin>>T;
	while(T--){
		char o;
		cin>>o;
		if(o=='i'){
			int x;
			cin>>x;
			s.insert(x);
		}
		else{
			cout<<*s.begin()<<endl;
			s.erase(s.begin());
		}
	}
	return 0;
}
```

### [STL2 合并果子](https://junior.local.cwoi.com.cn:8443/training/K027/problem/K)  
最开始没仔细看，差点写成区间dp了……  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

signed main(){
	priority_queue<int,vector<int>,greater<int>> q;
	int n,ans=0;
	cin>>n;
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		q.push(x);
	}
	while(q.size()>1){
		int x=q.top();
		q.pop();
		int y=q.top();
		q.pop();
		ans+=x+y;
		q.push(x+y);
	}
	cout<<ans;
	return 0;
}
```
### [STL2 丑数](https://junior.local.cwoi.com.cn:8443/training/K027/problem/L)  
难倒五年级的我的题，现在看来so easy~

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
priority_queue<int,vector<int>,greater<int>> q;
unordered_map<int,bool> mp;
signed main(){
	int n;
	cin>>n;
	q.push(2);
	q.push(3);
	q.push(5);
	q.push(7);
	while(--n>1){
		int x=q.top();
		q.pop();
		if(mp.find(x*2)==mp.end()){
			mp[x*2]=1;
			q.push(x*2);
		}
		if(mp.find(x*3)==mp.end()){
			mp[x*3]=1;
			q.push(x*3);
		}
		if(mp.find(x*5)==mp.end()){
			mp[x*5]=1;
			q.push(x*5);
		}
		if(mp.find(x*7)==mp.end()){
			mp[x*7]=1;
			q.push(x*7);
		}
	}
	cout<<q.top();
	return 0;
}
```
---
## 2025.1.17
寒假第一天训练，%你赛+补题，把一维dp及以前的补完了，感觉以前的题好简单，我怎么不会做啊……贴几道我认为有意义的题：  
### [dfs2 神秘数列](https://junior.local.cwoi.com.cn:8443/contest/K010/problem/11)  
我们正常dfs都是正序递归k，其实也可以倒序

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,ans;
int a[15];
void dfs(int k,int b[15]){
	if(k==1 && b[1]==m){
		ans++;
		return;
	}
	int c[15];
	for(int i=0;i<=k;i++){
		c[i]=b[i+1];
	}
	for(int i=1;i<k;i++){
		c[i]=b[i]-c[i];
		dfs(k-1,c);
		c[i]=b[i];
	}
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	dfs(n,a);
	cout<<ans;
	return 0;
}

```

### [bfs 给出一个自然数n和m个不同的十进制数字X1,X2,...,Xm ,找出由数字X1,X2,...,Xm构成的正整数,是n的最小倍数](https://junior.local.cwoi.com.cn:8443/training/K028/problem/L)  
这道题不给我说bfs我绝对不知道，这种数据范围小的求最小值可以用bfs，我得再品一品。  
查了，是什么分支定界法，不懂

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int unsigned long long
int a[15];
struct node{
	int val;
	string s;
};
queue<node> q;
signed main(){
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>a[i];
	}
	sort(a+1,a+1+m);
	q.push({0,""});
	while(q.size()){
		node t=q.front();
		q.pop();
		for(int i=1;i<=m;i++){
			if((t.val*10+a[i])%n==0 && t.val!=0){
				cout<<t.s+to_string(a[i])<<endl;
				return 0;
			}
			q.push({(t.val*10+a[i])%n,t.s+to_string(a[i])});
		}
	}
	return 0;
}
```

### [一维dp 打鼹鼠](https://junior.local.cwoi.com.cn:8443/training/K022/problem/O)  
有点像递推，有时候如果机器人这边推不出来就可以从另一方面鼹鼠的出现时间入手  

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int t,x,y;
}a[10005];
int f[10005];
int main(){
	int n,m,ans=0;
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>a[i].t>>a[i].x>>a[i].y;
	}
	for(int i=1;i<=m;i++){
		f[i]=1;
		for(int j=1;j<i;j++){
			if(abs(a[i].x-a[j].x)+abs(a[i].y-a[j].y)<=abs(a[i].t-a[j].t)){
				f[i]=max(f[i],f[j]+1);
			}
		}
		ans=max(ans,f[i]);
	}
	cout<<ans;
	return 0;
} 
```
---
## 2025.1.18
%你赛，历史新高，可惜t4爆空间了（本来写了30分暴力的），不然第一……  
小技巧：  
1.算空间

```cpp
cout<<sizeof(数组1+数组2+...+数组n)/1024.0/1024;
```
2.算时间

```cpp
double a=clock();
代码
代码
代码
double b=clock();
cout<<(a-b)/CLOCK_PER_SEC; 
```

### [P3916 图的遍历](https://www.luogu.com.cn/problem/P3916)  
80pts：暴搜  
100pts：与其求每个点能到的的未知点的最大值，不如求最大点能到达的点（简单图论有时候正着想想不通可以反着想，求对应点的答案不如求当前答案的对应点。即建反图再dfs。

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int> e[100005];
int ans[100005];
void dfs(int x,int y){
	if(ans[x]){
		return;
	}
	ans[x]=y;
	for(auto i:e[x]){
		dfs(i,y);
	}
}
int main(){
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		e[v].push_back(u);
	}
	for(int i=n;i>=1;i--){
		dfs(i,i);
	}
	for(int i=1;i<=n;i++){
		cout<<ans[i]<<' ';
	}
	return 0;
} 
```

### [P4047 [JSOI2010] 部落划分](https://www.luogu.com.cn/problem/P4047)  
看到"最小最大"问题可以想到二分，但是我们现在在学图论，于是考虑图论做法。  
最开始的n个点可以看成有n个部落，然后不断合并部落，使得最后剩下k个部落。每次合并要把距离最小的合并掉，合并n-k次，第n-k+1次的距离就是所求距离。观察这个过程，你会发现每次都是取最小距离的不同部落合并，考虑最小生成树算法。  
注意精度，因为欧几里得距离要开根，所以我们把答案留到最后再开根。当然，题解随文开根也没问题。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int u,v,w;
}e[1000005];
pair<int,int> g[1005];
int pre[1005];
int f(int x){
	if(x==pre[x]){
		return x;
	}
	else{
		return pre[x]=f(pre[x]);
	}
}
int d(int x,int y,int xx,int yy){
	return (yy-y)*(yy-y)+(xx-x)*(xx-x);
}
bool cmp(node i,node j){
	return i.w<j.w;
}
int main(){
	int n,k,num=0,ans=0,cnt=0;
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		pre[i]=i;
	}
	for(int i=1;i<=n;i++){
		int x,y;
		cin>>x>>y;
		g[i]={x,y};
	}
	for(int i=1;i<n;i++){
		for(int j=1;j<=n;j++){
			e[++num]={i,j,d(g[i].first,g[i].second,g[j].first,g[j].second)};
		}
	}
	sort(e+1,e+1+num,cmp);
	for(int i=1;i<=num;i++){
		int fu=f(e[i].u),fv=f(e[i].v);
		if(fu!=fv){
			pre[fu]=fv;
			cnt++;
			if(cnt==n-k+1){
				ans=e[i].w;
				break;
			}
		}
	}
	cout<<fixed<<setprecision(2)<<sqrt(ans);
	return 0;
}
```
### [P2865 [USACO06NOV] Roadblocks G](https://www.luogu.com.cn/problem/P2865)  
一道严格次短路裸题，当时听lx讲没听懂，于是因为这道题我把次短路和k短路都学了一遍，但具体原理还有待证明*~(还是太弱了~*  
次短路实际上是在最短路的基础上再搞一个次短路数组dis2，以dij为例，当当前最短路被筛掉时，可以作为次短路备选并入队，这样一个dij最短路次短路都能求出来。非严格次短路就到此为止，严格次短路还要加一步判断是否相等，其计数和最短路相似，这里不作赘述。  
k短路（A*）就完全不一样了，如果说次短路我还懵懵懂懂，k短路是真的一头雾水。大概就是用优先队列小根堆记录下来起点到当前点的距离，如果当前点成为堆顶并出队k次，那么这就是起点到当前点的k短路。严格k短路要加判断相等，我自己研究出来用map，实际上$O(1)$就行*~(再次感叹我的弱小~*  
另外，对于优先队列比较伪函数的定义，我还专门问了c老，才发现greater小根堆确实是从大到小排列，只是查询top的时候查询的是队列最后一个数。。。  
贴一下代码：  

次短路  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int> 
struct node{
	int u,v,w;
};
vector<node> e[5005];
int dis[5005],f[5005],dis2[5005];
int dij(int s,int ss){
	memset(dis,0x3f,sizeof(dis));
	memset(dis2,0x3f,sizeof(dis2));
	memset(f,0,sizeof(f));
	priority_queue<PII,vector<PII>,greater<PII>> q;
	q.push({dis[s]=0,s});
	while(q.size()){
		PII t=q.top();
		q.pop();
    //一定要注意是t.first啊啊啊，因为这个调了很久
		if(t.first>dis2[t.second]) continue;
		f[t.second]=1;
		for(auto i:e[t.second]){
			if(t.first+i.w<dis[i.v]){
				dis2[i.v]=dis[i.v];
				dis[i.v]=t.first+i.w;
				q.push({dis[i.v],i.v});
			}
			else if(dis[i.v]!=t.first+i.w && dis2[i.v]>t.first+i.w){//我说的就是这里，其实只需要判断一遍当前是否和最短路相等即可
				dis2[i.v]=t.first+i.w;
				q.push({dis2[i.v],i.v});
			}
		}
	}
	return dis2[ss];
}
int main(){
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		e[u].push_back({u,v,w});
		e[v].push_back({v,u,w});
	}
	cout<<dij(1,n);
	return 0;
}
```
k短路(A*)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int> 
struct node{
	int u,v,w;
};
struct P{
	int x,pre,to;//这个地方后面两个变量可以合并，这么写只是好理解
};
struct cmp{//重定义排序，看着是大于号实际上是从小到大排列
	bool operator()(P & i,P & j){
		return i.pre+i.to>j.pre+j.to;
	}
};
vector<node> e[5005];
int num[5005],dis[5005],f[5005];
void dij(int s){
	memset(dis,0x3f,sizeof(dis));
	memset(f,0,sizeof(f));
	priority_queue<PII,vector<PII>,greater<PII>> q;
	q.push({dis[s]=0,s});
	while(q.size()){
		PII t=q.top();
		q.pop();
		if(f[t.second]){
			continue;
		}
		f[t.second]=1;
		for(auto i:e[t.second]){
			if(dis[i.u]+i.w<dis[i.v]){
				dis[i.v]=dis[i.u]+i.w;
				q.push({dis[i.v],i.v});
			}
		}
	}
}
int astar(int s,int ss,int k){
	if(dis[s]==0x3f3f3f3f){
		return -1;
	}
	memset(num,0,sizeof(num));
	priority_queue<P,vector<P>,cmp> q;
	q.push({s,0,0});
	while(q.size()){
		P t=q.top();
		q.pop();
		num[t.x]++;
		if(num[ss]==k && t.pre+t.to>dis[s]){
			return t.pre+t.to;
		}
		if(num[t.x]>k){
			continue;
			
		}
		for(auto i:e[t.x]){
			
			P tt={i.v,i.w+t.pre,dis[i.v]};
			q.push(tt);//这种重定义排序的优先队列似乎不支持直接大括号打包入队
		}
	}
	return -1;
}
int main(){
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		e[u].push_back({u,v,w});
		e[v].push_back({v,u,w});
	}
	dij(n);
	cout<<astar(1,n,2);
	return 0;
}
```
---
## 2025.1.19
### [P3865 【模板】ST 表 && RMQ 问题](https://www.luogu.com.cn/problem/P3865)  
进击倍增&st表，个人认为是类似区间dp的dp，然鹅实际上最后一步查询还是没彻底懂为什么要再次max，可以勉强解释为log存在精度问题所以要求两个尽量覆盖完大集合的小集合，所谓可重复贡献问题其实就是允许交集或交集不影响。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int a[100005],f[100005][20],lg[100005];
signed main(){
	int n,m;
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%lld",&f[i][0]);
	}
	lg[1]=0;
	for(int i=2;i<=n;i++){
		lg[i]=lg[(i>>1)]+1;
	}
	for(int j=1;j<=lg[n];j++){
		for(int i=1;i+(1<<j)-1<=n;i++){
			f[i][j]=max(f[i][j-1],f[i+(1<<(j-1))][j-1]);
		}
	}
	while(m--){
		int l,r;
		scanf("%lld%lld",&l,&r);
		printf("%lld\n",max(f[l][lg[r-l+1]],f[r-(1<<lg[r-l+1])+1][lg[r-l+1]]));
	}
	return 0;
} 
```
### [[ABC367E] Permute K times](https://www.luogu.com.cn/problem/AT_abc367_e)  
hyc讲的是根据找规律发现这个变换满足结合律，于是可以用快速幂解。最后还是我看题解用纯倍增写的，我感觉倍增就是通过二进制优化时空的dp啊……*~(讲个笑话，这个转移方程是通过tarjan详解看懂的)~*

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long 
int a[200005],st[200005][128];
signed main() {
	int n,m;
	scanf("%lld%lld",&n,&m);
	for (int i=1;i<=n;i++) {
		scanf("%lld",&st[i][0]);
	}
	for (int i=1;i<=n;i++) {
		scanf("%lld",&a[i]);
	}
	for(int i=1;i<=60;i++){
		for(int j=1;j<=n;j++){
			st[j][i]=st[st[j][i-1]][i-1];
		}
	}
	int k=log2(m);
	for(int i=1;i<=n;i++){
		int t=i;
		for(int j=0;j<=k;j++){//正序倒序不影响
			if((m>>j)%2==1){
				t=st[t][j];
			}
		}
		printf("%lld ",a[t]);
	}
	return 0;
}//
```
### [P5151 HKE与他的小朋友](https://www.luogu.com.cn/problem/P5151)  
双倍经验，跟上道题几乎一模一样。  

```
#include<bits/stdc++.h>
using namespace std;
#define int long long
int f[100005][64],a[100005];//i到什么编号需要变2^j次
signed main(){
	int n,m;
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%lld",&f[i][0]);
	}
	for(int j=1;j<=40;j++){
		for(int i=1;i<=n;i++){
			f[i][j]=f[f[i][j-1]][j-1];
		}
		
	}
	for(int i=1;i<=n;i++){
		int ans=i;
		for(int j=40;j>=0;j--){
			if((m>>j)%2==1){
				ans=f[ans][j];
			}
		}
		a[ans]=i;
	}
	for(int i=1;i<=n;i++){
		printf("%lld ",a[i]);
	}
	return 0;
}
```
---
## 2025.1.20
今天晚到了半个小时，居然在集体打CF*~(说实话题都还没做完打什么比赛啊)~*我到的时候普遍做完了1～2题了，我就很慌，第一题重构了好几次代码，结果最后A了四道拿了并列第二，如果我把那半个小时拿回来的话……然鹅零基础hjy已经精通第五题并查集了，进步速度这么快，我很焦虑。  
[比赛链接（div.3，我觉得还蛮简单的）](http://vjudge.net/contest/687183)  
wbh讲得挺好，可惜我dp不行，下面几道题我就算大概知道原理也几乎道道看了题解，人已临近崩溃……  

### [P2880 [USACO07JAN] Balanced Lineup G](https://www.luogu.com.cn/problem/P2880)  
st表变式（最大最小值）

```cpp
#include<bits/stdc++.h>
using namespace std;
int f1[50005][25],f2[50005][25],lg[50005];
int main(){
	int n,q;
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++){
		scanf("%d",&f1[i][0]);
		f2[i][0]=f1[i][0];
	}
	lg[1]=0;
	for(int i=2;i<=n;i++){
		lg[i]=lg[(i>>1)]+1;
	}
	for(int j=1;j<=lg[n];j++){
		for(int i=1;i+(1<<j)-1<=n;i++){
			f1[i][j]=max(f1[i][j-1],f1[i+(1<<j-1)][j-1]);
			f2[i][j]=min(f2[i][j-1],f2[i+(1<<j-1)][j-1]);
		}
	}
	while(q--){
		int l,r;
		scanf("%d%d",&l,&r);
		int ma=max(f1[l][lg[r-l+1]],f1[r-(1<<lg[r-l+1])+1][lg[r-l+1]]);
		int mi=min(f2[l][lg[r-l+1]],f2[r-(1<<lg[r-l+1])+1][lg[r-l+1]]);
	//	cout<<ma<<' '<<mi<<endl;
		printf("%d\n",ma-mi);
	}
	return 0;
} 
```

### [P1414 又是毕业季II](https://www.luogu.com.cn/problem/P1414)  
st表变式（区间最大公因数）然而我觉得就是dp，看不到一点st表的影子。  
大概思路就是求每个因数的个数，当当前因数个数大于等于所求k时，就是其公因数，然后区间越小最大公因数个数越大，列转移方程。  
*~再次哭，现在几乎是绿题闭眼黄题不会的程度了，退化了好多……~*  
代码写得又点抽象，不懂可以翻题解。
```cpp
#include<bits/stdc++.h>
using namespace std;
int b[1000005];
int main(){
	int n,mx=0;
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		int x;
		scanf("%d",&x);
		mx=max(mx,x);
		for(int j=1;j*j<=x;j++){
			if(x%j==0){
				if(j==x/j){
					b[j]++;
				}
				else{
					b[j]++;
					b[x/j]++;
				}
			}
		}
	}
	for(int i=1;i<=n;i++){
		while(b[mx]<i) mx--;
		printf("%d\n",mx);
	}
	return 0;
} 
```
### [P8818 [CSP-S 2022] 策略游戏](https://www.luogu.com.cn/problem/P8818)  
这是正经st表，但是难点在"最优策略"，要像博弈一样考虑对方的预判。参考了[第一篇题解](https://www.cnblogs.com/crab-in-the-northeast/p/luogu-p8818.html)，仍然有些二懂，总之就是分类讨论互相预判，最后再按照游戏真正的顺序比较一遍就ok。  
不知道为什么突然插不了图片，这样代码可能看不懂，请参考第一篇题解。  


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+5,M=25;
const int inf=LONG_LONG_MAX,ine=LONG_LONG_MIN;//这一步挺坑的，1e15都不管用
int mxx[N][M],mxy[N][M],lg[N],mix[N][M],miy[N][M],mix1[N][M],mxx2[N][M];
signed main(){
	int n,m,q,num1=0,num2=0;
	scanf("%lld%lld%lld",&n,&m,&q);
	for(int i=1;i<=n;i++){
		int x;
		scanf("%lld",&x);
		mix[i][0]=mxx[i][0]=x;
		if(x>=0){
			mix1[i][0]=x;
			mxx2[i][0]=ine;
		}
		else{
			mxx2[i][0]=x;
			mix1[i][0]=inf;
		}
	}
	for(int i=1;i<=m;i++){
		scanf("%lld",&mxy[i][0]);
		miy[i][0]=mxy[i][0];
	}
	lg[1]=0;
	for(int i=2;i<=max(n,m);i++){
		lg[i]=lg[(i>>1)]+1;
	}
	for(int j=1;j<=lg[n];j++){
		for(int i=1;i+(1<<j)-1<=n;i++){
			mxx[i][j]=max(mxx[i][j-1],mxx[i+(1<<j-1)][j-1]);
			mix[i][j]=min(mix[i][j-1],mix[i+(1<<j-1)][j-1]);
			mix1[i][j]=min(mix1[i][j-1],mix1[i+(1<<j-1)][j-1]);	
			mxx2[i][j]=max(mxx2[i][j-1],mxx2[i+(1<<j-1)][j-1]);	
		}
	}
	for(int j=1;j<=lg[m];j++){
		for(int i=1;i+(1<<j)-1<=m;i++){
			mxy[i][j]=max(mxy[i][j-1],mxy[i+(1<<j-1)][j-1]);
			miy[i][j]=min(miy[i][j-1],miy[i+(1<<j-1)][j-1]);
		}
	}
	while(q--){
		int l1,l2,r1,r2,a,b,c,d,e,f,k1,k2,ans=ine;
		scanf("%lld%lld%lld%lld",&l1,&r1,&l2,&r2);
		k1=lg[r1-l1+1],k2=lg[r2-l2+1];
		a=min(miy[l2][k2],miy[r2-(1<<k2)+1][k2]);
		b=max(mxy[l2][k2],mxy[r2-(1<<k2)+1][k2]);
		c=max(mxx[l1][k1],mxx[r1-(1<<k1)+1][k1]);
		d=min(mix1[l1][k1],mix1[r1-(1<<k1)+1][k1]);
		e=max(mxx2[l1][k1],mxx2[r1-(1<<k1)+1][k1]);
		f=min(mix[l1][k1],mix[r1-(1<<k1)+1][k1]);
		ans=max(ans,c*((c>=0)?a:b));
		ans=max(ans,f*((f>=0)?a:b));
		if(d!=inf){
			ans=max(ans,d*((d>=0)?a:b));
		}
		if(e!=ine){
			ans=max(ans,e*((e>=0)?a:b));
		}
		printf("%lld\n",ans);
	}
	return 0;
}
```
### [P1352 没有上司的舞会](https://www.luogu.com.cn/problem/P1352)  
树形dp，然而如此简单的题我还是看了题解。  

```cpp
#include<bits/stdc++.h>
using namespace std;
int f[6006][15],vis[6006],rt[6005];
vector<int> e[6005];
void dfs(int x){
	vis[x]=1;
	for(auto i:e[x]){
		if(vis[i]==0){
			dfs(i);
			f[x][0]+=max(f[i][1],f[i][0]);
			f[x][1]+=f[i][0];
		}
	}
}
int main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>f[i][1];
	}
	for(int i=1;i<=n-1;i++){
		int u,v;
		cin>>u>>v;
		e[v].push_back(u);
		rt[u]=1;
	}
	for(int i=1;i<=n;i++){
		if(rt[i]==0){
			dfs(i);
			cout<<max(f[i][0],f[i][1]);
			break;
		}
	}
	return 0;
}
```
### [P8744 [蓝桥杯 2021 省 A] 左孩子右兄弟](https://www.luogu.com.cn/problem/P8744)  
仍然树形dp，需要根据样例给的图片贪心，发现当整棵树是链的时候最深。  

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int> e[100005];
int f[100005];
void dfs(int x){
	for(auto i:e[x]){
		dfs(i);
		f[x]=max(f[x],f[i]);
	}
	f[x]+=e[x].size();//这里会有一点难理解，为什么孩子个数要加上兄弟的长度？考虑到这里是dfs，我们的最优策略是一条链而不是左子树和右子树，有孩子的兄弟终将成为没孩子的兄弟的孩子！
}
int main(){
	int n;
	cin>>n;
	for(int i=1;i<n;i++){
		int x;
		cin>>x;
		e[x].push_back(i+1);
	}
	dfs(1);
	cout<<f[1];
	return 0;
}
```
### [P2016 战略游戏](https://www.luogu.com.cn/problem/P2016)  
树形dp。  

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int> e[1505];
int f[1505][15],vis[1505];
void dfs(int x,int pre){
	f[x][1]=1;//这里仍旧不懂为什么不能把初始化放在主函数的for循环里，或许是因为双边（？
	f[x][0]=0;
	for(auto i:e[x]){
		if(i==pre) continue;
		dfs(i,x);
		f[x][1]+=min(f[i][0],f[i][1]);
		f[x][0]+=f[i][1];
	}
}
int main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		int u,k;
		cin>>u>>k;
		for(int j=1;j<=k;j++){
			int v;
			cin>>v;
			e[u].push_back(v);
			e[v].push_back(u);
		}
	}
	dfs(0,-1);
	cout<<min(f[0][0],f[0][1]);
	return 0;
}
```
### [P8625 [蓝桥杯 2015 省 B] 生命之树](https://www.luogu.com.cn/problem/P8625)  
披着树形外皮的一维dp，根节点从哪儿开始都行。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int f[100005];
vector<int> e[100005];
void dfs(int x,int pre){
	for(auto i:e[x]){
		if(i==pre) continue;
		dfs(i,x);
		f[x]+=max(f[i],0ll);
	}
}
signed main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>f[i];
	}
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1,0);
	cout<<max(*max_element(f+1,f+1+n),0ll);
	return 0;
}
```
---
## 2025.1.21  

### [P1122 最大子树和](https://www.luogu.com.cn/problem/P1122)  
和上面那道题差不多，因为必须有一株花，所以最后不用将答案和比大小。
```cpp
#include<bits/stdc++.h>
using namespace std;
int a[16006],f[16006];
vector<int> e[16006];
void dfs(int x,int fa){
	//f[x]=a[x];
	for(auto i:e[x]){
		if(i==fa) continue;
		dfs(i,x);
		f[x]+=max(f[i],0);
	}
}
int main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		f[i]=a[i];
	} 
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1,0);
//	for(int i=1;i<=n;i++){
//		cout<<f[i]<<' ';
//	}
	cout<<*max_element(f+1,f+1+n);
	return 0;
}
```
### [[ABC361E] Tree and Hamilton Path 2](https://www.luogu.com.cn/problem/AT_abc361_e)  
因为"不需要回到起点"这一条件，我们先考虑要回到起点。如果要回到起点，答案就相当于起点到各点的路径$*2$。但是如果不回起点，中间就会有一条路径不乘二。当这条路径最大时，答案就是最小值。而树上的最长路径就是树的直径，所以答案就是总路径$*2$-树的直径。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
struct node{
	int v,w;
};
int f1[200005],f2[200005],ans;
vector<node> e[200005];
void dfs(int x,int fa){
	for(auto i:e[x]){
		if(i.v==fa) continue;
		dfs(i.v,x);
		if(f1[x]<f1[i.v]+i.w){
			f2[x]=f1[x];
			f1[x]=f1[i.v]+i.w;
		}
		else{
			f2[x]=max(f2[x],f1[i.v]+i.w);
		}
	}
	ans=max(ans,f1[x]+f2[x]);
}
signed main(){
	int n,cnt=0;
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v,w;
		cin>>u>>v>>w;
		e[u].push_back({v,w});
		e[v].push_back({u,w});
		cnt+=w;
	}
	dfs(1,0);
//	cout<<ans<<' '<<cnt<<endl;
	cout<<cnt*2-ans;
	return 0;
}
```
### [P1351 [NOIP2014 提高组] 联合权值](https://www.luogu.com.cn/problem/P1351)  
这道题我的初思路是dfs然后记录每个点的$father$和$pre-father$，但是这是一个图，会漏解，不可取。（其实这是一棵树，方法可取，但我不会，具体可看题解）  

然而实际上，我们可以换个思路出发。实际上，设计到答案的只有三个点：$x$、$father_x$和$prefather_x$。枚举$x$行不通，枚举$prefather_x$和枚举$x$没区别，所以我们把目光锁定在$father_x$这个中转站上。  

我们发现，对于这个无向图，$prefather_x$和$x$其实就是$father_x$的子节点，那么问题就转化成了对于一个点$u$，求$u$的任意两个子节点的权值乘积。  

一腔热血地开始码代码，发现还是不会，需要优化。这个时候，数学之神闪耀登场：  

我们要善用"**二倍俩未知数乘积**"这个东西，因为那是初一数学知二求二无中生有的知识点，*~不看题解根本想不到~*。看了样例我们会发现，我们要求的乘积实际是$2*w_i*w_j$，已知$2ab=(a+b)^2-a^2-b^2$，所以$2*w_i*w_j=(w_i+w_j)^2-w_i^2-w_j^2$。  

好样的，不要放弃，你距离优化到$O(N)$只差一步了。根据因式分解某公式*~(忘名了~*，或者自己推导，你会得到：$2*a_1*a_2+...+2*a_1*a_n+...=(a_1+a_2+...+a_n)^2-a_1^2-a_2^2-...-a_n^2$。因此，求两两权值积二倍之和的问题，已经被我们转化成了各兄弟节点的和平方与平方和，两者相减取模即可。  

求和问题解决了；而求最大值其实就是求各兄弟节点的最大值和非严格次大值的乘积，max一下就是答案了，比较简单不作赘述。  

一些小细节：1.注意取模的只有和没有最大值*~（虽然我没犯这错误但看讨论区很多人都犯了就提醒一下）~*。 2.取模数相减别忘了先加上这个模数再取模。  

写了好多……但谁能想到这只是黄题……贴一下代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int Mod=10007;
vector<int> e[200005];
int a[200005];
int main(){
	int n,ans=0,ma=0;
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);

	}
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<=n;i++){
		int mx1=0,mx2=0,ans1=0,ans2=0;
		for(auto j:e[i]){
			if(a[j]>mx1){
				mx2=mx1;
				mx1=a[j];
			}
			else{
				mx2=max(mx2,a[j]);
			}
			ans1=(ans1+a[j])%Mod;
			ans2=(ans2+a[j]*a[j]%Mod)%Mod;
		}
		ans=(ans+ans1*ans1%Mod+Mod-ans2)%Mod;
		ma=max(ma,mx1*mx2);
	}
	cout<<ma<<' '<<ans;
	return 0;
}
/*
4
1 4
1 2
1 3
2 9 4 1
*/
```
### [P2986 [USACO10MAR] Great Cow Gathering G](https://www.luogu.com.cn/problem/P2986)  
换根 dp，待详讲，并附上大佬总结的[八倍经验](https://www.luogu.com.cn/article/j4hnzwx8)。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+10;
struct node{
	int v,w;
};
int a[N],s[N],d[N],f[N];
vector<node> e[N];
void dfs1(int x,int fa){
	for(auto i:e[x]){
		if(i.v==fa) continue;
		d[i.v]=d[x]+i.w;
		dfs1(i.v,x);
		s[x]+=s[i.v];
	}
}
void dfs2(int x,int fa){
	for(auto i:e[x]){
		if(i.v==fa) continue;
		f[i.v]=f[x]-2*i.w*s[i.v]+i.w*s[1];
		dfs2(i.v,x);
	}
}
signed main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		s[i]=a[i];
	}
	for(int i=1;i<n;i++){
		int u,v,w;
		cin>>u>>v>>w;
		e[u].push_back({v,w});
		e[v].push_back({u,w});
	}
	dfs1(1,0);
	for(int i=1;i<=n;i++){
		f[1]+=a[i]*d[i];
	}
	dfs2(1,0);
//	for(int i=1;i<=n;i++){
//		cout<<f[i]<<' ';
//	}
	cout<<*min_element(f+1,f+1+n);
	return 0;
}
```
### [P3478 [POI2008] STA-Station](https://www.luogu.com.cn/problem/P3478)  
同上。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int s[1000005],f[1000005],d[1000005],n;
vector<int> e[1000005];
void dfs1(int x,int fa){
	for(auto i:e[x]){
		if(i==fa) continue;
		d[i]=d[x]+1;
		dfs1(i,x);
		s[x]+=s[i];
	}
	s[x]++;
}
void dfs2(int x,int fa){
	for(auto i:e[x]){
		if(i==fa) continue;
		f[i]=f[x]-s[i]+n-s[i];
		dfs2(i,x);
	}
}
signed main(){
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs1(1,0);
	for(int i=1;i<=n;i++) f[1]+=d[i];
	dfs2(1,0);
	int ma=0,ans=1;
	for(int i=1;i<=n;i++){
		if(ma<f[i]){
			ma=f[i];
			ans=i;
		}
	}
	cout<<ans;
	return 0;
}
```
### [[ABC348E] Minimize Sum of Distances](https://www.luogu.com.cn/problem/AT_abc348_e)  
同上。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int a[100005],s[100005],d[100005],f[100005];
vector<int> e[100005];
void dfs1(int x,int fa){
	for(auto i:e[x]){
		if(i==fa) continue;
		d[i]=d[x]+1;
		dfs1(i,x);
		s[x]+=s[i];
	}
}
void dfs2(int x,int fa){
	for(auto i:e[x]){
		if(i==fa) continue;
		f[i]=f[x]-s[i]+s[1]-s[i];
		dfs2(i,x);
	}
}
signed main(){
	int n;
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	for(int i=1;i<=n;i++){
		cin>>a[i];
		s[i]=a[i];
	}
	dfs1(1,0);
	for(int i=1;i<=n;i++){
		f[1]+=d[i]*a[i];
	}
	dfs2(1,0);
//	for(int i=1;i<=n;i++){
//		cout<<s[i]<<' ';
//	}
	cout<<*min_element(f+1,f+1+n);
	return 0;
}
```
### [[ABC220F] Distance Sums 2](https://www.luogu.com.cn/problem/AT_abc220_f)  
同上。  
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2*1e5+10;
vector<int> e[N];
int f[N],d[N],s[N];
void dfs1(int x,int fa){
	s[x]=1;
	for(auto i:e[x]){
		if(i==fa) continue;
		d[i]=d[x]+1;
		dfs1(i,x);
		s[x]+=s[i];
	}
}
void dfs2(int x,int fa){
	for(auto i:e[x]){
		if(i==fa) continue;
		f[i]=f[x]-s[i]*2+s[1];
		dfs2(i,x);
	}
}
signed main(){
	int n;
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs1(1,0);
	for(int i=1;i<=n;i++){
		f[1]+=d[i];
	}
	dfs2(1,0);
	for(int i=1;i<=n;i++){
		cout<<f[i]<<endl;
	}
	return 0;
}
```
### [P1395 会议](https://www.luogu.com.cn/problem/P1395)  
同上。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5*1e4+10;
vector<int> e[N];
int f[N],d[N],s[N];
void dfs1(int x,int fa){
	s[x]=1;
	for(auto i:e[x]){
		if(i==fa) continue;
		d[i]=d[x]+1;
		dfs1(i,x);
		s[x]+=s[i];
	}
}
void dfs2(int x,int fa){
	for(auto i:e[x]){
		if(i==fa) continue;
		f[i]=f[x]-s[i]*2+s[1];
		dfs2(i,x);
	}
}
signed main(){
	int n;
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs1(1,0);
	for(int i=1;i<=n;i++){
		f[1]+=d[i];
	}
	dfs2(1,0);
	int ma=0x3f3f3f3f,ans;
	for(int i=1;i<=n;i++){
		if(ma>f[i]){
			ma=f[i];
			ans=i;
		}
	}
	cout<<ans<<' '<<ma<<endl;
	return 0;
}
```
### [P1364 医院设置](https://www.luogu.com.cn/problem/P1364)  
同上。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int a[100005],s[100005],d[100005],f[100005];
vector<int> e[100005];
void dfs1(int x,int fa){
	for(auto i:e[x]){
		if(i==fa) continue;
		d[i]=d[x]+1;
		dfs1(i,x);
		s[x]+=s[i];
	} 
}
void dfs2(int x,int fa){
	for(auto i:e[x]){
		if(i==fa) continue;
		f[i]=f[x]-s[i]+s[1]-s[i];
		dfs2(i,x);
	}
}
signed main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		int u,v,v1;
		cin>>a[i]>>v>>v1;
		if(v!=0){
			e[i].push_back(v);
			e[v].push_back(i);
		}
		if(v1!=0){
			e[i].push_back(v1);
			e[v1].push_back(i);
		}
		s[i]=a[i];
	}
	dfs1(1,0);
	for(int i=1;i<=n;i++){
		f[1]+=d[i]*a[i];
//		cout<<d[i]<<' '<<a[i]<<endl;;
	}
//	cout<<f[1]<<endl;
	dfs2(1,0);
//	for(int i=1;i<=n;i++){
//		cout<<s[i]<<' ';
//	}
	cout<<*min_element(f+1,f+1+n);
	return 0;
}
```
### [B4016 树的直径](https://www.luogu.com.cn/problem/B4016)  
树的直径，可以用两次$dfs/bfs$先求到距离任意点最长的点$x$，再求距离点$x$最长的点$y$，$x$和$y$的距离就是树的直径。但是，不能求存在负边权的情况。  

还可以用$DP$求根结点的最长路+非严格次长路（不能重合）来实现整棵树的最长路（即树的直径）  

详见CSDN文章：[树的直径概念及求解](https://blog.csdn.net/yueguangmuyu/article/details/129502442)  

```cpp
#include<bits/stdc++.h>
using namespace std;
int f1[100005],f2[100005],ans;
vector<int> e[100005];
void dfs(int x,int fa){
	for(auto i:e[x]){
		if(i==fa) continue;
		dfs(i,x);
		if(f1[x]<f1[i]+1){
			f2[x]=f1[x];
			f1[x]=f1[i]+1;
		}
		else{
			f2[x]=max(f2[x],f1[i]+1);
		}
	}
	ans=max(ans,f1[x]+f2[x]);
}
int main(){
	int n;
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1,0);
	cout<<ans;
	return 0;
}
```
---
## 2025.1.22  
下午打新春欢乐赛，上午有点颓，所以只做了几道题。。。晚上打了CF Div.2，好不容易八点零五开始，结果只A了一道呜呜呜）

### [P2014 [CTSC1997] 选课](https://www.luogu.com.cn/problem/P2014)  
有依赖的背包，树形dp，一种题但是实现过程略有不同。这里推荐一个大佬写的：（感谢TA，我终于搞懂了，看完了洛谷题解、csdn部分题解、百度部分野生题解、oiwiki，都没有这篇文章给我的启发大……  
[树形DP&树形背包——深入理解](https://blog.csdn.net/qq_35866893/article/details/127304633)  
下面是此题代码：  

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int> e[305];
int w[305],f[305][305],rt[305],s[305];
void dfs(int x){
	f[x][1]=w[x];
	s[x]=1;
	for(auto i:e[x]){
		dfs(i);
		for(int j=s[x];j>=1;j--){
			for(int k=0;k<=s[i];k++){
				f[x][j+k]=max(f[x][j+k],f[x][j]+f[i][k]);
			}
		}
		s[x]+=s[i];
	}
}
int main(){
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		int x;
		cin>>x>>w[i];
		e[x].push_back(i);
	}
	m++;
	dfs(0);
	cout<<f[0][m];
	return 0;
} 
```
### [P1273 有线电视网](https://www.luogu.com.cn/problem/P1273)  
神题解：[【题解】洛谷 P1273 有线电视网 （树形dp）](https://blog.csdn.net/Rem_Inory/article/details/81054902)  
树形dp。  
代码在下面：

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int v,w;
};
vector<node> e[3005];
int a[3005],f[3005][3005],s[3005],n,m;
//以i为根节点连接用户数量为j的最大价值 
void dfs(int x,int fa){
	if(x>n-m){
		s[x]=1;
		f[x][1]=a[x-n+m];
		return;
	}
	for(auto i:e[x]){
		if(i.v==fa) continue;
		dfs(i.v,x);
		s[x]+=s[i.v];
		for(int j=s[x];j;j--){
			for(int k=1;k<=s[i.v]&&j-k>=0;k++){
				f[x][j]=max(f[x][j],f[x][j-k]+f[i.v][k]-i.w);
		//		cout<<x<<' '<<j<<' '<<f[x][j]<<endl;
			}
		}
	}
}
int main(){
	cin>>n>>m;
	for(int i=1;i<=n-m;i++){
		int k;
		cin>>k;
		for(int j=1;j<=k;j++){
			int v,w;
			cin>>v>>w;
			node t1={v,w},t2={i,w};
			e[i].emplace_back(t1);
			e[v].emplace_back(t2);
		}
	}
	for(int i=1;i<=m;i++){
		cin>>a[i];
	}
	for(int i=1;i<=n;i++){//以0为根节点（即什么也不转播）的最大价值为0 
		for(int j=1;j<=m;j++){
			f[i][j]=-0x3f3f3f3f;
		}
	}
	dfs(1,0);
	for(int i=m;i>=0;i--){
		if(f[1][i]>=0){
			cout<<i;
			return 0;
		}
	}
	return 0;
}
```
### [B3644 【模板】拓扑排序 / 家谱树](https://www.luogu.com.cn/problem/B3644)  
将入度为0的点入队并删边，直到删除的点数为$N$。当仍有剩余的点但没有入度为0的点时，该图有环。拓扑排序的复杂度为$O(N+M)$，SPFA的复杂度为$O(NM)$，所以判断环的时候用拓扑排序，判断负环的时候才用SPFA。  

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int> e[105];
int ru[105];
int main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		while(x!=0){
			e[i].emplace_back(x);
			ru[x]++;
			cin>>x;
		}
	}
	queue<int> q;
	for(int i=1;i<=n;i++){
		if(ru[i]==0){
			q.emplace(i);
		}
	}
	while(q.size()){
		int t=q.front();
		q.pop();
		cout<<t<<' ';
		for(auto i:e[t]){
			ru[i]--;
			if(ru[i]==0){
				q.push(i);
			}
		}
	}
	return 0;
} 
```
### [P3074 [USACO13FEB] Milk Scheduling S](https://www.luogu.com.cn/problem/P3074)  
dp+拓扑排序  

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int> e[10005];
int ru[10005],f[10005],a[10005],b[10005];
int main(){
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<=m;i++){
		int u,v;
		cin>>u>>v;
		e[u].emplace_back(v);
		ru[v]++;
	}
	queue<int> q;
	for(int i=1;i<=n;i++){
		if(ru[i]==0){
			q.push(i);
			b[i]=i;
			f[i]+=a[i];
		}
	}
	while(q.size()){
		int t=q.front();
		q.pop();
		int ma=0;
		for(auto i:e[t]){
			b[i]=b[t];
			f[i]=max(f[i],f[t]+a[i]);
			ru[i]--;
			if(ru[i]==0){
				q.push(i);
			}
		}
	}
	int ans=0;
	for(int i=1;i<=n;i++){
		ans=max(ans,f[i]);
	}
	cout<<ans;
	return 0;
} 
```
## 寒假/春节假期
由 2025.2.12~22 整理编辑，粗略，不全，因为忘了……  
### [P9121 [USACO23FEB] Hungry Cow B](https://www.luogu.com.cn/problem/P9121)  
USACO 真题，水水的橙题。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
signed main(){
	int n,d,cnt=0,ans=0,las=0;
	cin>>n>>d;
	for(int i=1;i<=n;i++){
		int a,b;
		cin>>a>>b;
		if(a-las<cnt){
			ans+=a-las;
			cnt-=a-las;
		}
		else{
			ans+=cnt;
			cnt=0;
		}
		las=a;
		cnt+=b;
//		cout<<ans<<endl;
	}
	if(d-las+1<cnt){
		ans+=d-las+1;
	}
	else{
		ans+=cnt;
	}
	cout<<ans;
	return 0;
} 
```
### [P1725 琪露诺](https://www.luogu.com.cn/problem/P1725)  
然而当时没有过 Hack，100 分 WA，现在调了一下发现是初始化不够小……这是一道 dp 题，从“上一步”转移过来，不过没有优化。当时好像是想出优化了来着，但是现在忘了，大概应该是用大根堆 log 级别直接找出“上一步”最大值不需要挨个枚举，总之写了没优化版本但因为数据太水 AC 了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=4*1e5+20;
int a[N],f[N];
signed main(){
    int n,l,r,ans=-0x3f3f3f3f;
    cin>>n>>l>>r;
    for(int i=0;i<=n;i++){
        cin>>a[i];
    }
    memset(f,-0x3f,sizeof(f));
    f[0]=0;
    for(int i=l;i<=r+n;i++){
        for(int j=l;j<=r && i-j>=0;j++){
            f[i]=max(f[i],f[i-j]+a[i]);
        }
    }
//    for(int i=l;i<=n+r;i++) cout<<f[i]<<' ';
//    cout<<endl;
    for(int i=n+1;i<=n+r;i++){
        ans=max(ans,f[i]);
    }
    cout<<ans;
    return 0;
}
```
### [P8845 [传智杯 #4 初赛] 小卡和质数](https://www.luogu.com.cn/problem/P8845)  
首次（可能）挑战位运算然而惨败而归，最后看了题解。对于异或，当且仅当最后一位不同才有可能是1，即只有可能是第一个质数2才有yes的可能。2的二进制为10，只有11异或10为1，其余质数异或2会在其它位上得到1，不满足“最后结果为 1”。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
signed main(){
    int T;
    cin>>T;
    while(T--){
        int a,b;
        cin>>a>>b;
        if((a==1 && b==2) || (a==2 && b==1)) cout<<"Yes\n";
        else cout<<"No\n";
    }
    return 0;
}
```
### [P2015 二叉苹果树](https://www.luogu.com.cn/problem/P2015)
树形dp。观察根节点 $u$ 和与之相连的点 $v$ 的关系，我们会发现以点 $v$ 为根节点保留的树枝数 $k$ 和以点 $u$ 为根节点保留的树枝数 $j$ 的关系，再推出转移方程即可。树形dp大概都这样，思考根节点和子节点之间的关系，大概率是三层循环（枚举子节点、枚举根节点状态、枚举子节点状态）  
至于为什么要倒序遍历，至今没懂。
```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
    int v,w;
};
const int N=6*1e4+10;
vector<node> e[N];
int s[N],f[N][N];//以i为根结点保留j根树枝的最大苹果数
void dfs(int x,int pre,int m){
    for(auto i:e[x]){
        if(i.v==pre) continue;
        dfs(i.v,x,m);
        s[x]+=s[i.v]+1;
        for(int j=min(s[x],m);j>=0;j--){
            for(int k=min(s[i.v],j-1);k>=0;k--){
                f[x][j]=max(f[x][j],f[x][j-k-1]+f[i.v][k]+i.w);
            }
        }
    }
}
int main(){
    int n,m;
    cin>>n>>m;
    for(int i=1;i<n;i++){
        int u,v,w;
        cin>>u>>v>>w;
        e[u].push_back({v,w});
        e[v].push_back({u,w});
    }
    dfs(1,0,m);
    cout<<f[1][m];
    return 0;
}
```
### [P11667 [USACO25JAN] Astral Superposition B](https://www.luogu.com.cn/problem/P11667)  
打 USACO 铜级当场 AK 晋级银级，就不讲了。 

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
const int N=1005;
int a[N][N],b[N][N],c[N][N];
void run(){
	int n,dx,dy,ans=0;
	cin>>n>>dy>>dx;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			b[i][j]=0;
			c[i][j]=0;
			char x;
			cin>>x;
			if(x=='W'){
				a[i][j]=0;
			}
			if(x=='B'){
				a[i][j]=2;
				b[i][j]=1;
				c[i][j]=1;
			}
			if(x=='G'){
				a[i][j]=1;
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(a[i][j]==2){
				int tx=i-dx,ty=j-dy;
				if(tx<1 || ty<1){
				//	cout<<123123<<endl;
				//	cout<<tx<<' '<<ty<<endl;
					cout<<-1<<endl;
					return;
				}
				if(a[tx][ty]==0){
				//	cout<<456456<<endl;
					cout<<-1<<endl;
					return;
				}
				b[tx][ty]=1;
				tx=i+dx,ty=j+dy;
				if(tx>=1 && tx<=n && ty>=1 && ty<=n){
					c[tx][ty]=2;
				}
				
				
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(a[i][j]==1){
				if(c[i][j]==2){
					if(b[i][j]==1){
						c[i][j]=0;
					}
					else{
						c[i][j]=1;
					}
				}
				if(b[i][j]==1 && c[i][j]==1){
				//	cout<<789789<<endl;
					cout<<-1<<endl;
					return;
				}
				else if(b[i][j]==1){
					int tx=i+dx,ty=j+dy;
					if(tx>=1 && ty>=1 && tx<=n && ty<=n){
						if(a[tx][ty]==1 && b[tx][ty]==1){
						//	cout<<10101010<<endl;
							cout<<-1<<endl;
							return;
						}
						if(a[tx][ty]==0){
				//			ans++;
						}
					}
				}
				else if(c[i][j]==1){
					int tx=i-dx,ty=j-dy;
					if(tx<1 || ty<1){
					//	cout<<i<<' '<<j<<' '<<tx<<' '<<ty<<endl;
					//	cout<<10111011<<endl;
						cout<<-1<<endl;
						return;
					}
					if(a[tx][ty]==1 && c[tx][ty]==1){
					//	cout<<10121012<<endl;
						cout<<-1<<endl;
						return;
					}
				}
				else{
					int tx=i-dx,ty=j-dy,f=0;
					if(tx>=1 && tx<=n && ty>=1 && ty<=n){
						if(a[tx][ty]==1){
							if(b[tx][ty]==1){
								c[i][j]=1;
								f=1;
							}
						}
					}
					if(f==0){
						tx=i+dx,ty=j+dy;
						if(tx>=1 && ty>=1 && tx<=n && ty<=n){
							if(a[tx][ty]==1){
								if((b[tx][ty]==0 && c[tx][ty]==1) || (b[tx][ty]==0 && c[tx][ty]==0)){
									f=1;
									c[tx][ty]=1;
									b[i][j]=1;
								}
							}
						}
					}
					if(f==0){
						b[i][j]=1;
					//	ans++;
					}
				}
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			ans+=b[i][j];
		}
	}
	cout<<ans<<endl;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T;
	cin>>T;
	while(T--){
		run();
	}
	return 0;
} 
```
### [P11668 [USACO25JAN] It's Mooin' Time II B](https://www.luogu.com.cn/problem/P11668)  
同上。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
int a[N],b[N],c[N],d[N],e[N],f[N];
//ÿ����������ꡢ�δ���ꡢ�״γ�����ꡢ���ִ�� 
signed main(){
	int n,ans=0,cnt=0;
	scanf("%lld",&n);
	for(int i=1;i<=n;i++){
		int x;
		scanf("%lld",&f[i]);
		x=f[i];
		if(d[x]==0){
			c[x]=i;
			e[++cnt]=i;
		}
		if(a[x]<i){
			b[x]=a[x];
			a[x]=i;
		}
		else{
			b[x]=max(b[x],i);
		}
		d[x]++;
	}
	sort(e+1,e+1+cnt);
	for(int i=1;i<=n;i++){
	//	cout<<f[i]<<' '<<a[i]<<' '<<b[i]<<' '<<c[i]<<' '<<d[i]<<endl;
		int x=f[i];
		if(d[x]>=2){
			int t=lower_bound(e+1,e+1+cnt,b[x])-e;
		//	cout<<t<<endl;
			t--;
			if(e[t]<b[x]){
				if(c[x]<b[x]){
					t--;
				}
		//		cout<<t<<endl;
				ans+=t;
			}
			d[x]=0;
		}
	}
	cout<<ans;
	return 0;
}
```
### [P11669 [USACO25JAN] Cow Checkups B](https://www.luogu.com.cn/problem/P11669)
同上。  
这道题赛场上做出来挺激动的，因为这好像是我为数不多（也可能是第一次）自己想出来的 dp。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=7505;
int ans[N],a[N],b[N],f[N][N],s[N];
int main(){
	//cout<<sizeof(f)/1024.0/1024;
	int n,cnt=0;
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d",&a[i]);
	}
	for(int i=1;i<=n;i++){
		scanf("%d",&b[i]);
		s[i]=s[i-1];
		if(a[i]==b[i]){
			s[i]++;
			cnt++;
		}
	}
	for(int i=1;i<=n;i++){
		f[i][i]+=(a[i]==b[i]);
		
	}
	for(int i=1;i<n;i++){
		swap(a[i],a[i+1]);
		f[i][i+1]=(a[i]==b[i])+(a[i+1]==b[i+1]);
		swap(a[i],a[i+1]);
	}
	for(int l=3;l<=n;l++){
		for(int i=1;i+l-1<=n;i++){
			int j=i+l-1;
			f[i][j]=f[i+1][j-1]+(b[j]==a[i])+(b[i]==a[j]);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j++){
	//		cout<<i<<' '<<j<<' '<<f[i][j]+cnt-s[j]+s[i-1]<<endl;
			ans[f[i][j]+cnt-s[j]+s[i-1]]++;
		}
	}
	for(int i=0;i<=n;i++){
		printf("%d\n",ans[i]);
	}
	return 0;
}
```
### [P11670 [USACO25JAN] Cow Checkups S](https://www.luogu.com.cn/problem/P11670)  
银级第一题，因为和铜级第三题神似所以为了关联浪费了半天的时间，这启示我应该**把每道题当作全新的题做**，这样才不会导致类似“和原题太像所以忽略了细节”的问题。第二题是贪心/数学/最优策略问题，我当时时间不多了果断放弃，第三题我感觉挺简单的但是错了。  
第一篇题解也是这道题，认真看了题解规范所以一遍过，当时一直在蹲洛谷把题弄出来，期待了一个星期……但是，这份代码在 USACO 上是过了的，在洛谷上不知道为什么 36 分 RE 了。  
洛谷上其它题解还有 $\mathcal{O}(N)$ 的解法我没想出来，也没看。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5*1e5+10;
int a[N],b[N];
vector<int> c[N],d[N];
int erfen1(int l,int r,int x,int f){
	int ans=-1,mid;
	while(l<=r){
		mid=(l+r)>>1;
		if(c[f][mid]>=x){
			ans=mid;
			r=mid-1;
		}
		else{
			l=mid+1;
		}
	}
	return ans;
}
int erfen2(int l,int r,int x,int f){
	int ans=-1,mid;
	while(l<=r){
		mid=(l+r)>>1;
		if(c[f][mid]>x){
			ans=mid;
			r=mid-1;
		}
		else{
			l=mid+1;
		}
	}
	return ans;
}
int derfen1(int l,int r,int x,int f){
	int ans=-1,mid;
	while(l<=r){
		mid=(l+r)>>1;
		if(d[f][mid]>=x){
			ans=mid;
			r=mid-1;
		}
		else{
			l=mid+1;
		}
	}
	return ans;
}
int derfen2(int l,int r,int x,int f){
	int ans=-1,mid;
	while(l<=r){
		mid=(l+r)>>1;
		if(d[f][mid]>x){
			ans=mid;
			r=mid-1;
		}
		else{
			l=mid+1;
		}
	}
	return ans;
}
signed main(){
//	cout<<log2(500005);
	int n,ans=0;
	scanf("%lld",&n);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
		d[a[i]].push_back(i);
	}
	for(int i=1;i<=n;i++){
		scanf("%lld",&b[i]);
		c[b[i]].push_back(i);
	}
	for(int i=1;i<=n;i++){//������ת 
		ans+=(a[i]==b[i])*(n*(n+1)/2-(n-i+1)*i);
	}
//	cout<<ans<<endl;
	/*
//	cout<<ans<<endl;
	for(int i=1;i<=n;i++){
		for(auto j:c[a[i]]){
	//		cout<<i<<' '<<j<<' '<<ans<<endl;
			ans+=min(n-max(i,j)+1,min(i,j));
		}
	}
	*/
	for(int i=1;i<=n;i++){
	//	int t=lower_bound(c[a[i]],c[a[i]]+c[a[i]].size(),i)-c[a[i]];
		
		int t1=erfen1(0,c[a[i]].size()-1,i,a[i]),t2=erfen1(0,c[a[i]].size()-1,n+1-i,a[i])-1;
		if(t2==-2 && c[a[i]][c[a[i]].size()-1]<n+1-i){
			t2=c[a[i]].size()-1;
		}
		if(t1>=0 && t2>=0 && t2>=t1){
			ans+=(t2-t1+1)*i;
		}
	//	cout<<"3��"<<i<<' '<<t1<<' '<<t2<<' '<<ans<<endl;
		t1=erfen1(0,c[a[i]].size()-1,n-i+1,a[i]),t2=erfen1(0,c[a[i]].size()-1,i,a[i])-1;
		if(t2==-2 && c[a[i]][c[a[i]].size()-1]<i){
			t2=c[a[i]].size()-1;
		}
		if(t1>=0 && t2>=0 && t2>=t1){
			ans+=(t2-t1+1)*(n-i+1);
		}
	//	cout<<"2��"<<n-i+1<<' '<<t1<<' '<<t2<<' '<<ans<<endl;
	}
	
	for(int i=1;i<=n;i++){
		int t1=derfen1(0,d[b[i]].size()-1,n-i+1,b[i]),t2=derfen2(0,d[b[i]].size()-1,i,b[i])-1;
		if(t2==-2 && d[b[i]][d[b[i]].size()-1]<=i){
			t2=d[b[i]].size()-1;
		}
		if(t1>=0 && t2>=0 && t2>=t1){
			ans+=(t2-t1+1)*(n-i+1);
		}
	//	cout<<"1��"<<n-i+1<<' '<<t1<<' '<<t2<<' '<<ans<<endl;
		t1=derfen2(0,d[b[i]].size()-1,i,b[i]),t2=derfen1(0,d[b[i]].size()-1,n-i+1,b[i])-1;
		if(t2==-2 && d[b[i]][d[b[i]].size()-1]<n-i+1){
			t2=d[b[i]].size()-1;
		}
		if(t1>=0 && t2>=0 && t2>=t1){
			ans+=(t2-t1+1)*i;
		}
	//	cout<<"4��"<<i<<' '<<t1<<' '<<t2<<' '<<ans<<endl;
	}
	printf("%lld\n",ans);
	return 0;
}
```
### [P1272 重建道路](https://www.luogu.com.cn/problem/P1272)  
当时好像是自己挑战这道蓝题结果没对就看了题解来着，当时还在感叹只有一篇题解勉强和自己的状态定义相同，具体的忘了自己看吧……  

```cpp
#include<bits/stdc++.h>
using namespace std;
//f[i][j]: 以i为根结点删去j个节点所需切断的最小道路数
//f[i][j]=min(f[i][j],f[i][j-k]+f[v][k])
vector<int> e[155];
int f[155][155],sz[155],ans=0x3f3f3f3f;
void d(int x,int fa){
    sz[x]++;
    for(auto i:e[x]){
        if(i==fa) continue;
        d(i,x);
        sz[x]+=sz[i];
    }
    f[x][sz[x]]=1;
    f[x][0]=0;
}
void dfs(int x,int fa,int m){
    for(auto i:e[x]){
        if(i==fa) continue;
        
        dfs(i,x,m);
        //sz[x]+=sz[i];
        for(int j=sz[x]-1;j>0;j--){
            for(int k=0;k<=j;k++){
                f[x][j]=min(f[x][j],f[x][j-k]+f[i][k]);
            //f[x][j]=min(f[x][j],f[x][j-sz[i]-1]+1);
            }
        
        }
    }
    //if(x!=1) f[x][sz[x]]=1;
    if(sz[x]-m>=0){
        ans=min(ans,f[x][sz[x]-m]+f[x][sz[x]]);
    }
}
int main(){
    int n,m;
    cin>>n>>m;
    for(int i=0;i<=151;i++){
        for(int j=0;j<=151;j++){
            f[i][j]=0x3f3f3f3f;
        }
    }
    for(int i=0;i<=n;i++){
        f[i][0]=0;
    }
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    d(1,0);
    f[1][sz[1]]=0;
    dfs(1,0,m);
    //for(int i=2;i<=n;i++) ans=min(ans,f[i][m]+1);
    cout<<ans;
    return 0;
}
```
### [P1250 种树](https://www.luogu.com.cn/problem/P1250)  
差分约束，学聪明了，最短路实在不行就最长路。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
    int v,w;
};
vector<node> e[30005];
int dis[30005],vis[30005];
void spfa(int x){
    memset(dis,-0x3f,sizeof(dis));
    memset(vis,0,sizeof(vis));
    queue<int> q;
    q.push(x);
    dis[x]=0;
    while(q.size()){
        int t=q.front();
        q.pop();
        vis[t]=0;
        for(auto i:e[t]){
            if(dis[i.v]<dis[t]+i.w){
                dis[i.v]=dis[t]+i.w;
                if(vis[i.v]==0){
                    q.push(i.v);
                    vis[i.v]=1;
                }
            }
        }
    }
}
int main(){
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=m;i++){
        int u,v,w;
        cin>>u>>v>>w;
        e[u-1].push_back({v,w});
    }
    for(int i=1;i<=n;i++){
        e[i-1].push_back({i,0});
        e[i].push_back({i-1,-1});
    }
    spfa(0);
    cout<<dis[n];
    return 0;
}
```
### [P3374 【模板】树状数组 1](https://www.luogu.com.cn/problem/P3374) 
学了树状数组，只能说发明这个的人简直是天才，而且对二进制运用得淋漓尽致。  
[[CSDN] lowbit](https://blog.csdn.net/oyoung_2012/article/details/79932394)  
[[CSDN] 树状数组原理详解](https://blog.csdn.net/2405_87814990/article/details/143028035)  
[[bilibili] 完全理解树状数组](https://www.bilibili.com/video/BV1pE41197Qj/?spm_id_from=333.337.search-card.all.click)  
搭配以上食用更佳，lowbit 函数可以用 x&(~x+1) 来写。  

```cpp
#include<bits/stdc++.h>
using namespace std;
int tree[500005];
inline int lowbit(int x){
	return x&(-x);
}

int main(){
	int n,m;
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>tree[i];
		for(int j=1;j<lowbit(i);j<<=1){
			tree[i]+=tree[i-j];
		}
	}
	while(m--){
		int o,x,y;
		cin>>o>>x>>y;
		if(o==1){
			for(int i=x;i<=n;i+=lowbit(i)){
				tree[i]+=y;
			}
		}
		else{
			int ansr=0,ansl=0;
			for(int i=y;i>=1;i-=lowbit(i)){
				ansr+=tree[i];
			}
			for(int i=x-1;i>=1;i-=lowbit(i)){
				ansl+=tree[i];
			}
			cout<<ansr-ansl<<endl;
		}
	}
	return 0;
}
```
### [P3368 【模板】树状数组 2](https://www.luogu.com.cn/problem/P3368)   
上面是单点修改区间查询，这道是区间修改单点查询，记得没错的话应该还有区间修改和区间查询。  

```cpp
#include<bits/stdc++.h>
using namespace std;
int tree[500005];
inline int lowbit(int x){
	return x&(-x);
}
int main(){
	int n,m,las=0;
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		int x;
		cin>>x;
		tree[i]=x-las;
		for(int j=1;j<lowbit(i);j<<=1){
			tree[i]+=tree[i-j];
		}
		las=x;
	}
	while(m--){
		int o;
		cin>>o;
		if(o==1){
			int x,y,k;
			cin>>x>>y>>k;
			for(int i=x;i<=n;i+=lowbit(i)){
				tree[i]+=k;
			}
			for(int i=y+1;i<=n;i+=lowbit(i)){
				tree[i]-=k;
			}
		}
		else{
			int x,ans=0;
			cin>>x;
			for(int i=x;i>=1;i-=lowbit(i)){
				ans+=tree[i];
			}
			cout<<ans<<endl;
		}
	}
	return 0;
}
```
### [P1908 逆序对](https://www.luogu.com.cn/problem/P1908)  
一道很有启发性的题，我们可以对于值域来进行树状数组维护，类似桶、map，这样做的好处是能保证"$a_i\lt{a_j}$"的条件，最后也只需要统计前面出现的次数就行，但是需要用离散化或者 map。本题是求逆序对，正难则反，我们求正序对的个数再用总数减去即可。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
struct node{
	int id,val;
}a[500005];
bool cmp(node i,node j){
	if(i.val==j.val) return i.id<j.id;
	return i.val<j.val;
}
inline int lowbit(int x){
	return x&(-x);
}
int b[500005],tree[500005];
signed main(){
	int n,ans=0;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i].val;
		a[i].id=i;
	} 
	sort(a+1,a+1+n,cmp);
	for(int i=1;i<=n;i++){
		b[a[i].id]=i;
	}
	for(int i=1;i<=n;i++){
		ans+=i-1;
		for(int j=b[i];j>=1;j-=lowbit(j)){
			ans-=tree[j];
		}
		for(int j=b[i];j<=n;j+=lowbit(j)){
			tree[j]++;
		}
	}
	cout<<ans<<endl;
	return 0;
} 
```
这里附上一份线段树做法。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define int long long
const int N=5e5+10;
int tree[N<<2],lz[N<<2],a[N],c[N];
struct node{
	int val,id;
}b[N];
bool cmp(node i,node j){
	if(i.val==j.val) return i.id<j.id;
	return i.val<j.val;
}
void PushUp(int rt){
	tree[rt]=tree[rt<<1]+tree[rt<<1|1];
}
void Build(int rt,int l,int r){
	if(l==r){
		tree[rt]=a[l];
		return;
	}
	int mid=(l+r)>>1;
	Build(rt<<1,l,mid);
	Build(rt<<1|1,mid+1,r);
	PushUp(rt);
}
void PushDown(int rt,int ln,int rn){
	if(lz[rt]){
		tree[rt<<1]+=ln*lz[rt];
		tree[rt<<1|1]+=rn*lz[rt];
		lz[rt<<1]+=lz[rt];
		lz[rt<<1|1]+=lz[rt];
		lz[rt]=0;
	}
}
void UpDate_edge(int L,int R,int C,int rt,int l,int r){
	if(L<=l && r<=R){
		tree[rt]+=C*(r-l+1);
		lz[rt]+=C;
		return;
	}
	int mid=(l+r)>>1;
	PushDown(rt,mid-l+1,r-mid);
	if(L<=mid){
		UpDate_edge(L,R,C,rt<<1,l,mid);
	}
	if(R>mid){
		UpDate_edge(L,R,C,rt<<1|1,mid+1,r);
	}
	PushUp(rt);
}
void UpDate_dot(int L,int C,int rt,int l,int r) {
	if(l==r){
		tree[rt]+=C;
		return;
	}
	int mid=(l+r)>>1;
	if(L<=mid){
		UpDate_dot(L,C,rt<<1,l,mid);
	}
	else{
		UpDate_dot(L,C,rt<<1|1,mid+1,r);
	}
	PushUp(rt);
}
int Query(int L,int R,int rt,int l,int r){
	if(L<=l && r<=R){
		return tree[rt];
	}
	int mid=(l+r)>>1,Ans=0;
	PushDown(rt,mid-l+1,r-mid);
	if(L<=mid){
		Ans+=Query(L,R,rt<<1,l,mid);
	}
	if(mid<R){
		Ans+=Query(L,R,rt<<1|1,mid+1,r);
	}
	return Ans;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int n,ans=0;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>b[i].val;
		b[i].id=i;
	}
	sort(b+1,b+1+n,cmp);
	for(int i=1;i<=n;i++){
		c[b[i].id]=i;
	}
	Build(1,1,n);
	for(int i=1;i<=n;i++){
		UpDate_dot(c[i],1,1,1,n);
		ans+=i-Query(1,c[i],1,1,n);
	}
	cout<<ans;
	return 0;
}
```
### [P6225 [eJOI 2019] 异或橙子](https://www.luogu.com.cn/problem/P6225)
当时很难现在很简单系列。注意异或的性质，和一个点在任意区间出现的次数。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=2*1e5+10;
int tree1[N],a[N],tree2[N],b[N],c[N];
inline int lowbit(int x){
	return x&(-x);
}
signed main(){
	int n,q,cnt=0;
	scanf("%lld%lld",&n,&q);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
//		tree[i]=a[i];
//		for(int j=1;j<lowbit(i);j<<=1){
//			tree[i]^=tree[i-j];
//		}
		if(i&1){
			b[++cnt]=a[i];
			tree1[cnt]=a[i];
			for(int j=1;j<lowbit(cnt);j<<=1){
				tree1[cnt]^=tree1[cnt-j];
			}
		}
		else{
			c[cnt]=a[i];
			tree2[cnt]=a[i];
			for(int j=1;j<lowbit(cnt);j<<=1){
				tree2[cnt]^=tree2[cnt-j];
			}
		}
	}
	while(q--){
		int o,x,y;
		scanf("%lld%lld%lld",&o,&x,&y);
		if(o==1){
			if(x&1){
				for(int i=(x>>1)+1;i<=cnt;i+=lowbit(i)){
					tree1[i]^=a[x]^y;
				}
			}
			else{
				for(int i=(x>>1);i<=cnt;i+=lowbit(i)){
					tree2[i]^=a[x]^y; 
				}
			}
//			for(int i=x;i<=n;i+=lowbit(i)){
//				tree[i]^=a[x]^y;
//			}
			a[x]=y;
		}
		else{
			if((x&1)!=(y&1)){
				printf("0\n");
				continue;
			}
			int ansr=0,ansl=0;
			if(x&1){
				for(int i=(y>>1)+1;i>=1;i-=lowbit(i)){
					ansr^=tree1[i];
				}
				for(int i=(x-2>>1)+1;i>=1;i-=lowbit(i)){
					ansl^=tree1[i];
				}
			}
			else{
				for(int i=(y>>1);i>=1;i-=lowbit(i)){
					ansr^=tree2[i];
					
				}
				for(int i=(x-2>>1);i>=1;i-=lowbit(i)){
					ansl^=tree2[i];
				}
			} 
			printf("%lld\n",ansr^ansl);
//			for(int i=y;i>=1;i-=lowbit(i)){
//				ansr^=tree[i];
//			}
//			for(int i=x-1;i>=1;)
		}
	}
	return 0;
}
```
### [P5459 [BJOI2016] 回转寿司](https://www.luogu.com.cn/problem/P5459)  
一道和李倬颍调了一个上午但很简单的题。。值域树状数组，值域很大，所以需要离散化或者动态开点，但我不会所以用了 map。

```cpp
#include<bits/stdc++.h> 
using namespace std;
#define int long long
const int N=1e5+10,M=1e10+10;
int a[N],s[N];
map<int,int> tree;
inline int lowbit(int x){
	return x&(-x);
}
inline void UpDate(int L,int C,int n){
	for(int i=L;i<=n;i+=lowbit(i)){
		tree[i]+=C;
	}
}
inline int Query(int R){
	int ansr=0;
	for(int i=R;i>=1;i-=lowbit(i)){
		ansr+=tree[i];
	}
	return ansr;
}
signed main(){
	int n,L,R,ans=0,mxn=0;
	scanf("%lld%lld%lld",&n,&L,&R);
	s[0]=M;
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i]);
		s[i]=s[i-1]+a[i];
		mxn=max(mxn,s[i]);
	}UpDate(M,1,mxn);
	for(int i=1;i<=n;i++){
		int l=Query(s[i]-R-1),r=Query(s[i]-L);
		ans+=r-l;
		UpDate(s[i],1,mxn);
	}printf("%lld",ans);
	return 0;
}
```
### [P1171 售货员的难题](https://www.luogu.com.cn/problem/P1171) 
状压 dp，吴冠承讲得很好，还专门做了 ppt 很用心，这才是完全把我们当小白啊……我竟然觉得很简单。  
主要是不要吝啬于枚举，把变化量都循环出来就行，或者也可以从等式入手。  

```cpp
#include<bits/stdc++.h>
using namespace std;
int f[25][1<<21];//前i个村庄，走没走过的状态，的最小值
int w[25][25];//第i个村庄到第j个村庄的路程 
inline bool check(int x,int y){//判断状态x的第y位是否为1 
	if(x&(1<<(y-1))) return 1;
	else return 0;
}
int main(){
	//cout<<(1<<21);
//	cout<<(sizeof(f)+sizeof(w))/1024.0/1024;
	
	int n,ans=1e9;
	cin>>n;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			cin>>w[i][j];
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<(1<<n);j++){
			f[i][j]=1e9;
		}
	}
	f[1][1]=0;
	for(int k=1;k<(1<<n);k+=2){//枚举状态 
		for(int j=1;j<=n;j++){//从j走到i 
			for(int i=1;i<=n;i++){
				if(i==j) continue;
				if(!check(k,j) || !(check(k,i))) continue;
			//	cout<<i<<' '<<k<<' '<<j<<' '<<(k^(1<<(i-1)))<<' '<<f[i][k]<<' '<<f[j][k^(1<<(i-1))]<<' '<<w[j][i]<<endl;
				f[i][k]=min(f[i][k],f[j][k^(1<<(i-1))]+w[j][i]);
			}
		}
	}
	for(int i=1;i<=n;i++){
		ans=min(f[i][(1<<n)-1]+w[i][1],ans);
	}
	cout<<ans;
//	cout<<f[n][(1<<n)-1]+w[n][1];
	return 0;
}
```
### [P1896 [SCOI2005] 互不侵犯](https://www.luogu.com.cn/problem/P1896)  
感觉评分虚高，总之就是勤写check函数注释。  
还学到了一个小优化：可以提前把不相邻的提取出来，这样在后续枚举状态的时候可以省掉好一部分。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int f[15][105][1<<15];//前i行j个国王状态为k的方案数 
int a[1<<15];//每一个数在二进制下1的个数 
int b[1<<15];//无相邻的状态 
inline bool check1(int x){//判断相邻 
	if(((x>>1)&x)|((x<<1)&x)) return 0;
	else return 1;
}
inline bool check2(int x,int y){//判断上三个格子 
	if((x&y)|((x>>1)&y)|((x<<1)&y)) return 0;
	else return 1;
}
signed main(){
	int n,m,num=0,ans=0;
	cin>>n>>m;
	for(int i=0;i<(1<<n);i++){
		int t=i,cnt=0;
		while(t){
			if(t&1) cnt++;
			t>>=1;
		}
		a[i]=cnt;
		if(check1(i)) b[++num]=i;
	}
	f[0][0][0]=1;
	for(int i=1;i<=n;i++){
			for(int k1=1;k1<=num;k1++){
				for(int k2=1;k2<=num;k2++){
					if(!check2(b[k2],b[k1])) continue;
					for(int j=a[b[k1]];j<=m;j++){
						f[i][j][b[k1]]+=f[i-1][j-a[b[k1]]][b[k2]];
					}
				}
			}
	}
	for(int i=1;i<=num;i++){
		ans+=f[n][m][b[i]];
	}
	cout<<ans;
	return 0;
}
```
### [P10975 Mondriaan's Dream](https://www.luogu.com.cn/problem/P10975)  
其实难点在于看出ta是状压，并且处理竖着摆放怎么记录的问题。然而这种看起来复杂的只需要把所有情况列举出来再分别想措施即可。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int f[12][(1<<12)];//当前行的状态（竖：上1下0）的方案数 
inline bool check1(int x,int y){//判断上一行状态x与当前行状态y是否满足上1下0 
	if(x&y) return 0;
	else return 1;
}
inline bool check2(int x,int y,int m){//判断当前行状态y除了上一行x的竖外，是否满足连续0有偶数个 
	y|=x;
	int cnt=0;
	for(int i=1;i<=m;i++){
		if(y&1){
			if(cnt&1){
				return 0;
			}
			cnt=0;
		}
		else{
			cnt++;
		}
		if(y) y>>=1;
	}
	if(cnt&1) return 0;
	else return 1;
}
inline int run(int n,int m){
	int ans=0;
	memset(f,0,sizeof(f));
	for(int i=0;i<(1<<m);i++){
		if(check2(0,i,m)) f[1][i]=1;
	}
	for(int i=2;i<=n;i++){
		for(int k1=0;k1<(1<<m);k1++){//上一行的状态 
			for(int k2=0;k2<(1<<m);k2++){//当前行的状态 
				if(!(check1(k1,k2)) || !(check2(k1,k2,m))) continue;
				f[i][k1]+=f[i-1][k2];
			}
			if(i==n) break;
		}
	}
	
//	for(int i=1;i<=n;i++){
//		for(int j=0;j<(1<<m);j++){
//			cout<<i<<' '<<j<<' '<<f[i][j]<<endl;
//		}
//	}
	return f[n][0];
	//f[k2][i]+=f[k1][i-1];
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int n,m;
	cin>>n>>m;
	while(n&&m){
		cout<<run(n,m)<<'\n';
		cin>>n>>m;
	} 
	return 0;
}
```
### [P2704 [NOI2001] 炮兵阵地](https://www.luogu.com.cn/problem/P2704)  
状压。影响了两行，即变化量多了一个，就多加一维、多一层循环。（一定不要忘删调试时候的输出啊）

```cpp
wang #include<bits/stdc++.h>
using namespace std;
const int M=(1<<10)+10,N=105;
int nums[M],a[N][N],f[N][M][M],b[M],c[N];
/*
nums: 每个状态在二进制下1的个数
a:  1可0不可 
c: 二进制下的a 
f: 前i行，第i行状态为j，第i-1行状态为k，的最大部队数
f[i][j][k]=max(f[i-1][k][第i-2行的状态]+nums[i],f[i][j][k]);
限制：1.同行的每个1间隔要大于2  2.j、k1、k2相与不能为1 3.驻扎在平原上 
b: 满足限制1的状态 
*/
inline bool check1(int x){//限制1 
	if(x&((x>>1)|(x>>2))) return 0;
	else return 1;
}
inline bool check2(int x,int y,int z){//限制2 
	if(x&(y|z)) return 0;
	else return 1;
}
inline bool check3(int x,int y){//限制3 
	if((~y)&x) return 0;
	else return 1;
} 
int main(){
//	cout<<(sizeof(nums)+sizeof(a)+sizeof(f)+sizeof(b))/1024.0/1024;
	int n,m,num=0,ans=0;
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		string s;
		cin>>s;
		for(int j=0;j<s.size();j++){//初始化a、c 
			a[i][j+1]=(s[j]=='P');
			c[i]=(c[i]<<1)+a[i][j+1];
		}
	}
	for(int i=0;i<(1<<m);i++){//预处理nums 
		int t=i;
		while(t){
			if(t&1) nums[i]++;
			t>>=1;
		}
	}
	for(int i=0;i<(1<<m);i++){//预处理b 
		if(check1(i)){
			b[++num]=i;
		}
	} 
	for(int i=1;i<=n;i++){
		for(int j=1;j<=num;j++){//第i行的状态 
			if(!check3(b[j],c[i])) continue;
			for(int k1=1;k1<=num;k1++){//第i-1行的状态 
				if(!check3(b[k1],c[i-1])) continue;
				for(int k2=1;k2<=num;k2++){//第i-2行的状态 
					if(!(check2(b[j],b[k1],b[k2]))) continue;
					if(!check3(b[k2],c[i-2])) continue;
					f[i][b[j]][b[k1]]=max(f[i][b[j]][b[k1]],f[i-1][b[k1]][b[k2]]+nums[b[j]]);
					if(i==n){
				//		if(f[i][b[j]][b[k1]]==7)cout<<i<<' '<<b[j]<<' '<<b[k1]<<' '<<b[k2]<<' '<<f[i][b[j]][b[k1]]<<endl;
						ans=max(ans,f[i][b[j]][b[k1]]);
					}
				}
			}
		}
	}
	cout<<ans;
	return 0;
}
```
### [P1879 [USACO06NOV] Corn Fields G](https://www.luogu.com.cn/problem/P1879)  
板子，但是要注意不要写那些乱七八糟奇奇怪怪抽象到自己都看不懂的位运算。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int Mod=100000000,M=(1<<12)+10,N=15;
int a[N],b[M],f[N][M];
inline bool check1(int x){//判断左右相邻
	if(x&((x>>1)|(x<<1))) return 0;
	else return 1; 
}
inline bool check2(int x,int y){//判断上下相邻 
	if(x&y) return 0;
	else return 1;
}
inline bool check3(int x,int y){//判断是否适合种草 
	if(x&(~y)) return 0;
	else return 1;
}
signed main(){
	int n,m,ans=0,num=0;
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			int x;
			cin>>x;
			a[i]=(a[i]<<1)+x;
		}
	}
	for(int i=0;i<(1<<m);i++){
		if(check1(i)){
			b[++num]=i;
		}
	}
	for(int i=1;i<=num;i++){
		if(check3(b[i],a[1])){
			f[1][b[i]]=1;
		}
	}
	for(int i=2;i<=n;i++){
		for(int j=1;j<=num;j++){//第i行
			if(!check3(b[j],a[i])) continue; 
			for(int k=1;k<=num;k++){//第i-1行 
				if(!check2(b[j],b[k]) || !check3(b[k],a[i-1])) continue;
				f[i][b[j]]+=f[i-1][b[k]]%Mod;
			}
		}
	}
	for(int i=1;i<=num;i++){
		if(check3(b[i],a[n])) ans+=f[n][b[i]]%Mod;
	}
	cout<<ans%Mod;
	return 0;
}
```
## 2025.2.18
一个重要的日子：学会了数位 dp 模板和最基础的变式，但挑战紫题蓝题无果……
### [P2602 [ZJOI2010] 数字计数](https://www.luogu.com.cn/problem/P2602) 
准确来说是十三号交的，但是十八号理解了。记忆化搜索真是个好东西，最后时间复杂度能优化到 $\mathcal{O}(\text{状态数}\times{\text{种类数}})$。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int f[15][15][2][2],nums[15];
int dfs(int step,int x,int sum,bool _0,bool top){//当前位置 x出现次数 是否前导0 是否影响后面
    if(step==0){
    	return sum;
	}
    if(f[step][sum][_0][top]>=0){
		return f[step][sum][_0][top];
	}
	int Ans=0;
    for(int i=0;i<=9;i++){
        if(top&&i>nums[step]){
        	f[step][sum][_0][top]=Ans;
			return Ans;
		}
        //cout<<i<<endl;
        Ans+=dfs(step-1,x,sum+(((!_0)||i)&&(i==x)),_0&&(i==0),top&~(i<nums[step]));
    }
	f[step][sum][_0][top]=Ans;
    return Ans;
}
inline int GetAns(int x,int y){
    int num=0;
    memset(nums,0,sizeof(nums));
    memset(f,-1,sizeof f);
    while(x){
    	nums[++num]=x%10;
		x/=10;
	}
    return dfs(num,y,0,1,1);
}
signed main(){
	int l,r;
    cin>>l>>r;
    //GetAns(r,1);
    for(int i=0;i<10;i++){
    	cout<<GetAns(r,i)-GetAns(l-1,i)<<' ';
	}
	return 0;
}
```
### [P2657 [SCOI2009] windy 数](https://www.luogu.com.cn/problem/P2657)
注意**不含前导零**。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int nums[15];//拆分数字 
int num;//数字位数 
int dp[15][15];
int dfs(int step,int pre,bool flag,bool is_zero){
	//当前位数 前一位数字 是否到达上限 是否前导零
	if(step<=0) return 1;
	if(!flag && pre>0 && dp[step][pre]!=-1) return dp[step][pre];
	int cnt=0;
	for(int i=0;i<=(flag?nums[step]:9);i++){
		if(is_zero || abs(i-pre)>=2){
			cnt+=dfs(step-1,i,flag&&(i==nums[step]),is_zero&&(i==0));
		}
	}
	if(!flag) dp[step][pre]=cnt;
	return cnt;
}
int get(int x){
	memset(dp,-1,sizeof(dp));
	memset(nums,0,sizeof(nums));
	int num=0;
	while(x){
		nums[++num]=x%10;
		x/=10;
	}
	return dfs(num,0,1,1);
}
signed main(){
	int a,b;
	scanf("%lld%lld",&a,&b);
	printf("%lld",get(b)-get(a-1));
	return 0;
} 
```
### [P8764 [蓝桥杯 2021 国 BC] 二进制问题](https://www.luogu.com.cn/problem/P8764)
钱承泽说的是对的，评分确实虚高，只需要在模板上作修改，但是我还是重打了几遍熟悉。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int nums[60],dp[60][60];
int dfs(int step,bool flag,int num,int k){
	if(step<=0){
		if(num==k){
			return 1;
		}
		else{
			return 0;
		}
	}
	if(!flag && dp[step][num]!=-1) return dp[step][num];
	int cnt=0;
	for(int i=0;i<=(flag?nums[step]:1);i++){
		cnt+=dfs(step-1,flag&&(i==nums[step]),num+(i==1),k);
	}
	if(!flag){
		dp[step][num]=cnt;
	}
	return cnt;
} 
int get(int n,int k){
	memset(nums,0,sizeof(nums));
	memset(dp,-1,sizeof(dp));
	int num=0;
	while(n){
		nums[++num]=n%2;
		n>>=1;
	}
	return dfs(num,1,0,k);
}
signed main(){
	int n,k;
	scanf("%lld%lld",&n,&k);
	printf("%lld",get(n,k));
	return 0;
}
```
### [P4999 烦人的数学作业](https://www.luogu.com.cn/problem/P4999)
同上。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int Mod=1e9+7;
int dp[20][5][165],nums[20];
int dfs(int step,bool flag,int num){
	if(step<=0) return num%Mod;
	if(dp[step][flag][num]!=-1) return dp[step][flag][num]%Mod;
	int cnt=0;
	for(int i=0;i<=(flag?nums[step]:9);i++){
		cnt+=dfs(step-1,flag&&(i==nums[step]),num+i)%Mod;
	}
	return dp[step][flag][num]=cnt%Mod;
}
int get(int x){
	memset(nums,0,sizeof(nums));
	memset(dp,-1,sizeof(dp));
	int num=0;
	while(x){
		nums[++num]=x%10;
		x/=10;
	}
	return dfs(num,1,0)%Mod;
}
signed main(){
	int T;
	scanf("%lld",&T);
	while(T--){
		int l,r;
		scanf("%lld%lld",&l,&r);
		printf("%lld\n",(get(r)+Mod-get(l-1))%Mod);
	}
	return 0;
}
```
### [AT_abc029_d [ABC029D] 1](https://www.luogu.com.cn/problem/AT_abc029_d)
难得的一道黄题。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int dp[15][5][100],nums[15];
int dfs(int step,bool flag,int num){
	if(step<=0) return num;
	if(dp[step][flag][num]!=-1) return dp[step][flag][num];
	int cnt=0;
	for(int i=0;i<=(flag?nums[step]:9);i++){
		cnt+=dfs(step-1,flag&&(i==nums[step]),num+(i==1));
	}
	return dp[step][flag][num]=cnt;
}
int get(int x){
	memset(nums,0,sizeof(nums));
	memset(dp,-1,sizeof(dp));
	int num=0;
	while(x){
		nums[++num]=x%10;
		x/=10;
	}
	return dfs(num,1,0);
}
signed main(){
	int x;
	scanf("%lld",&x);
	printf("%lld\n",(get(x)));
	return 0;
}
```
### [P4124 [CQOI2016] 手机号码](https://www.luogu.com.cn/problem/P4124)
一道半独立做出来的蓝题，说是半独立是因为是先听了钱承泽讲大致做法才独立做出来的，不过还是兴奋了好久。  
不过还是要仔细看数据范围，那个十位数确实有点坑。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int nums[15],dp[15][2][2][2][2][10][10][2];
int dfs(int step,bool top,bool _3,bool _8,bool _4,int pre1,int pre2,int num,bool _0){
	if(step<=0) return _3&&(num==11);
	if(dp[step][top][_3][_8][_4][pre1][pre2][_0]!=-1) return dp[step][top][_3][_8][_4][pre1][pre2][_0];
	int cnt=0;
	for(int i=0;i<=(top?nums[step]:9);i++){
		if(_8 && i==4) continue;
		if(_4 && i==8) continue;
		if(_0 && i==0) continue;
		cnt+=dfs(step-1,top&&(i==nums[step]),_3||(step<=num-2 && i==pre1 && i==pre2),_8||(i==8),_4||(i==4),i,pre1,num,_0&&(i==0));
	}
	return dp[step][top][_3][_8][_4][pre1][pre2][_0]=cnt;
} 
int get(int x){
	memset(dp,-1,sizeof(dp));
	int num=0;
	while(x){
		nums[++num]=x%10;
		x/=10;
	}
	return dfs(11,1,0,0,0,0,0,num,1);
}
signed main(){
	int l,r;
	scanf("%lld%lld",&l,&r);
	printf("%lld",get(r)-get(l-1));
	return 0;
}
```
## 2025.2.22
### [CF1659E AND-MEX Walk](https://www.luogu.com.cn/problem/CF1659E)
这道题在洛谷交不起所以看不到记录。周六一天都在做这道题，而且是在看题解的情况下做的。上午a了，下午写了题解：[题解：CF1659E AND-MEX Walk](https://www.luogu.com.cn/article/uy3xsa67)。  
这道题很有启发性。并查集可以判断两点是否连通，特别是那种边有限制的题问两点间是否存在路径。  
这道题还让我深入了解了按位与。位运算、数学、新定义、找规律相关，可以先深入探究、转化运算本身的性质，再探究特殊数字，如 0、1、2，最后从特殊到一般。  
还学到了 struct 内部函数，如果要排序可以：[[CSDN] C++中的结构体内嵌比较函数](https://blog.csdn.net/qq_43803508/article/details/103977546)

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long //可以不用 long long
struct edge{//存边，当然也可以随输入随存不用结构体
	int u,v,w;
}e[100005];
struct bingchaji{//用结构体成员函数写并查集，比二维并查集写起来简单些
	int fa[100005];
	bingchaji(){//初始化
		for(int i=1;i<=100000;i++){
			fa[i]=i;
		}
	}
	int find(int x){//寻找祖先
		if(fa[x]==x){
			return x;
		}
		else{
			return fa[x]=find(fa[x]);
		}
	}
	bool query(int x,int y){//查询祖先是否相等
		return find(x)==find(y);
	}
	void merge(int x,int y){//把 x 和 y 放在一个集合里
		fa[find(x)]=find(y);
	}
}a[35],b[35];
//a：第一步所需并查集
//b: 第二步所需并查集
/*
当ans=0：所有的w中至少有一个二进制位都是1
当ans=1：在遇到“1”之前先遇到了偶数边相连 
*/
int get(int x,int y,int m){
	for(int i=1;i<=30;i++){
		if(a[i].query(x,y)){
			return 0;
		}
	}
	for(int i=2;i<=30;i++){
		if(b[i].query(x,0)){
			return 1;
		}
	}
	return 2;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
//	cout<<(sizeof(e)+sizeof(a)+sizeof(b))/1024.0/1024;
	int n,m,q;
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>e[i].u>>e[i].v>>e[i].w;
	}
	for(int i=1;i<=m;i++){//第一步预处理
		int cnt=1,t=e[i].w;
		while(t){
			if(t&1){//如果当前位为1就把边加入集合
				a[cnt].merge(e[i].u,e[i].v);
			}
			t>>=1;
			cnt++;
		}
	} 
	for(int i=2;i<=30;i++){
		b[i]=a[i];
		for(int j=1;j<=m;j++){
			if(!(e[j].w&1)){//如果为偶数边权就把两端点加入一个集合中
				b[i].merge(e[j].u,0);
				b[i].merge(e[j].v,0);
			}
		}
	}
	cin>>q;
	while(q--){
		int x,y;
		cin>>x>>y;
		cout<<get(x,y,m)<<'\n';
	}
	return 0;
}
```
## 2025.2.23
### [[洛谷AT_abc241_e] [ABC241E] Putting Candies](https://www.luogu.com.cn/problem/AT_abc241_e)  
一道关于模的数学题啊，借助 ai 理解了一下，但是理解了很久……于是写了一篇[题解](https://www.luogu.com.cn/article/del0e0mu)加深理解。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int a[200005],s[200005],mp[200005];
signed main(){
	int n,m,f=0;
	cin>>n>>m;
	for(int i=0;i<n;i++){
		cin>>a[i];
	}
	for(int i=0;i<n;i++){
		mp[i]=-1;//余数可能为0 
	}
	for(int i=1;i<=m;i++){
		s[i]=s[i-1]+a[s[i-1]%n];
		if(mp[s[i-1]%n]!=-1){
			f=i-1;
			break;
		}
		mp[s[i-1]%n]=i;
		//cout<<i<<endl;
	}
	if(f==0){
		cout<<s[m];
		return 0;
	}
	int q=mp[s[f]%n];
	cout<<s[q-1]+(s[f]-s[q-1])*((m-q+1)/(f-q+1))+(s[q-1+(m-q+1)%(f-q+1)]-s[q-1]);//循环不是从1开始，下标要注意偏移 
	return 0;
}
```
## 2025.2.26
### [[洛谷P5304] [GXOI/GZOI2019] 旅行者](https://www.luogu.com.cn/problem/P5304)  
这道题也是相当的巧妙啊，因为是**两个**集合，所以用**二进制位**来枚举，最后用超级源点和超级汇点求两个集合之间的点的最短路。我还学了 vector 的一些东西，比如每次 push_back 后只要没有新空间 capasity 就会成倍增长，所以可以用```vector<int> ().swap(vec);```来把空间清空，而```clear()```并不会清空 capasity。不过按这道题来看，可能更需要```clear()```一些。相关文章在此：[[CSDN] C++ vector内存分配及正确释放](https://blog.csdn.net/pure_dreams/article/details/124178166?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522b1a7aadab0465d345fd65a9914a6b022%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=b1a7aadab0465d345fd65a9914a6b022&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-2-124178166-null-null.142^v101^pc_search_result_base4&utm_term=%E6%B8%85%E7%A9%BAvector&spm=1018.2226.3001.4187)。  
不过一定要注意循环里面的变量不要跟外层循环和外面的变量重复了，devc++并不会报错，这种错误我已经犯了很多次了……  
不过不知道为什么，最开始 devc++能编译但不能运行，输入了个 T 好像就死循环卡出了，但是洛谷在线 IDE都能。虽然最后的 AC 代码 devc++也能运行就是了。  
（2025.3.8）上面这一段是针对 abc 考试的某题。题解里的```~0ull>>1```是 long long 的最大值。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+10;
struct node{
	int v,w;
};
int a[N],dis[N],vis[N];//感兴趣的城市编号 
vector<node> ee[N],e[N];
inline int dij(int s1,int z1){
	memset(dis,0x3f,sizeof(dis));
	memset(vis,0,sizeof(vis));
	priority_queue<pair<int,int>,vector<pair<int,int> >,greater<pair<int,int> > > q;
	q.push({dis[s1]=0,s1});
	while(q.size()){
		pair<int,int> t=q.top();
		q.pop();
		if(vis[t.second]) continue;
		vis[t.second]=1;
		for(auto i:e[t.second]){
			if(t.first+i.w<dis[i.v]){
				dis[i.v]=t.first+i.w;
				q.push({dis[i.v],i.v});
			}
		}
	}
   // cout<<dis[z1]<<endl;
	return dis[z1];
}
void run(){
	int n,m,kk,ans=1e18;
	scanf("%lld%lld%lld",&n,&m,&kk);
	for(int i=1;i<=n+2;i++){
		vector<node> ().swap(ee[i]);
	} 
	for(int i=1;i<=m;i++){
		int u,v,w;
		scanf("%lld%lld%lld",&u,&v,&w);
		ee[u].push_back({v,w});
	}
	for(int i=1;i<=kk;i++){
		scanf("%lld",&a[i]);
	}
	for(int i=0;(1<<i)<=kk;i++){
		for(int j=1;j<=n+2;j++){
			vector<node> ().swap(e[j]);
            for(auto k:ee[j]){
                e[j].push_back(k);
            }
		}
		
		for(int j=1;j<=kk;j++){
			if(j&(1<<i)){
				e[n+1].push_back({a[j],0});
			}
			else{
				e[a[j]].push_back({n+2,0});
			}
		}
		ans=min(ans,dij(n+1,n+2));
		/*
		for(int j=1;j<=n+2;j++){
			for(auto k:e[j]){
				cout<<j<<' '<<k.v<<' '<<k.w<<endl;
			}
		}
		cout<<endl;
		*/
		for(int j=1;j<=n+2;j++){
			vector<node> ().swap(e[j]);
            for(auto k:ee[j]){
                e[j].push_back(k);
            }
		}
		for(int j=1;j<=kk;j++){
			if(j&(1<<i)){
				e[a[j]].push_back({n+2,0});
			}
			else{
				e[n+1].push_back({a[j],0});
			}
		}
		ans=min(ans,dij(n+1,n+2));
        /*
        for(int j=1;j<=n+2;j++){
			for(auto k:e[j]){
				cout<<j<<' '<<k.v<<' '<<k.w<<endl;
			}
		}
		cout<<endl;
        */
	}
	printf("%lld\n",ans);
}
signed main(){
	int T;
	scanf("%lld",&T);
	while(T--){
		run();
	}
	return 0;
}
```
## 2025.2.27
### [P3403 跳楼机](https://www.luogu.com.cn/problem/P3403)
学了同余最短路，自我感觉理解得比较清楚了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<long long,int> 
const int N=1e5+10;
struct node{
	int v,w;
	node(int x,int y): v(x),w(y){}
};
vector<node> e[N];
int x[5];
long long dis[N];
bool vis[N];
inline void dij(int s){
	memset(dis,0x7f,sizeof(dis));
	memset(vis,0,sizeof(vis));
	priority_queue<PII,vector<PII>,greater<PII> > q;
	q.push(make_pair(dis[s]=0,s));
	while(!q.empty()){
		PII t=q.top();
		q.pop();
		if(vis[t.second]) continue;
		vis[t.second]=1;
		for(auto i:e[t.second]){
			if(dis[i.v]>t.first+i.w){
				dis[i.v]=t.first+i.w;
				q.push(make_pair(dis[i.v],i.v));
			}
		}
	}
}
int main(){
	long long h,ans=0;
	scanf("%lld%d%d%d",&h,&x[1],&x[2],&x[3]);
	h--;
	sort(x+1,x+4);
	for(int i=2;i<=3;i++){
		for(int j=0;j<x[1];j++){
			e[j].emplace_back(node((j+x[i])%x[1],x[i]));
		}
	}
	dij(0);
	for(int i=0;i<x[1];i++){
		if(h>=dis[i]){
			ans+=(h-dis[i])/x[1]+1;
		}
		
	}
	printf("%lld",ans);
	return 0;
}
```
### [P2371 [国家集训队] 墨墨的等式](https://www.luogu.com.cn/problem/P2371)
除了不能模 0 外和其它题没什么区别。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<long long,int> 
const int N=5e5+10;
struct node{
	int v,w;
	node(int x,int y): v(x),w(y){}
};
vector<node> e[N];
int x[15];
long long dis[N];
bool vis[N];
inline void dij(int s){
	memset(vis,0,sizeof(vis));
	priority_queue<PII,vector<PII>,greater<PII> > q;
	q.push(make_pair(dis[s]=0,s));
	while(!q.empty()){
		PII t=q.top();
		q.pop();
		if(vis[t.second]) continue;
		vis[t.second]=1;
		for(auto i:e[t.second]){
			if(dis[i.v]>t.first+i.w){
				dis[i.v]=t.first+i.w;
				q.push(make_pair(dis[i.v],i.v));
			}
		}
	}
}
int main(){
	long long ans=0,l,r;
	int n,xx=0x3f3f3f3f,cnt=0;
	scanf("%d%lld%lld",&n,&l,&r);
	l--;
	for(int i=1;i<=n;i++){
		int t;
		scanf("%d",&t);
		if(t){
			xx=min(xx,t);
			x[++cnt]=t;
		}
	}
	for(int i=0;i<xx;i++){
		dis[i]=1e18;
	}
	for(int i=1;i<=cnt;i++){
		for(int j=0;j<xx;j++){
			if(x[i]==xx) continue;
			e[j].emplace_back(node((j+x[i])%xx,x[i]));
		}
	}
	dij(0);
	for(int i=0;i<xx;i++){
		if(r>=dis[i]){
			ans+=(r-dis[i])/xx+1;
			
		}
		if(l>=dis[i]){
			ans-=(l-dis[i])/xx+1;
		}
	}
	printf("%lld",ans);
	return 0;
}
```
（3.8 补：笑死过了一周根本不会，还得找时间写详解……）
## 2025.3.4
### [P1073 [NOIP 2009 提高组] 最优贸易](https://www.luogu.com.cn/problem/P1073)
一道分层图。我现在分层图算是入门了（？  
感觉分层图就是分步图，当这几步互不影响的时候。这道题走路、买入、卖出没什么影响，唯一受到的影响是最初输入的图中的起点终点是否连通。感觉和 dp 的无后效性很像诶，翻了题解好像有人说什么 dagdp……

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int> 
const int N=1e5+10,M=5e5+10;
struct node{
	int v,w;
	node(int tt1,int tt2): v(tt1),w(tt2){}
};
int w[N],dis[N*3];
bool vis[N*3];
vector<node> e[N*3];
inline int spfa(int qq,int zz){
	memset(vis,0,sizeof(vis));
	memset(dis,-0x3f,sizeof(dis));
	queue<int> q;
	q.push(qq);
	dis[qq]=0;
	while(!q.empty()){
		int t=q.front();
		q.pop();
		vis[t]=0;
		for(auto i:e[t]){
			if(!vis[t] && dis[i.v]<dis[t]+i.w){
				dis[i.v]=dis[t]+i.w;
				vis[i.v]=1;
				q.push(i.v);
			}
		}
	}
	if(dis[zz]<=0){
		return 0;
	}
	else return dis[zz];
}
int main(){
	int n,m;
	scanf("%d%d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%d",&w[i]);
	}
	for(int i=1;i<=m;i++){
		int x,y,z;
		scanf("%d%d%d",&x,&y,&z);
		e[x].emplace_back(node(y,0));
		e[n+x].emplace_back(node(n+y,0));
		e[n*2+x].emplace_back(node(n*2+y,0));
		if(z==2){
			e[y].emplace_back(node(x,0));
			e[n+y].emplace_back(node(n+x,0));
			e[n*2+y].emplace_back(node(n*2+x,0));
		}
	}
	for(int i=1;i<=n;i++){
		e[i].emplace_back(node(n+i,-w[i]));
		e[n+i].emplace_back(node(n*2+i,w[i]));
	}
	printf("%d\n",spfa(1,n*3));
	return 0;
} 
```
## 2025.3.8
### [P4926 [1007] 倍杀测量者](https://www.luogu.com.cn/problem/P4926)  
是紫题，但我感觉差分约束的题其实都蛮简单的……评分虚高了属于，但还是**我的第一道紫题**。    
（2025/3/20）第一道紫题降蓝了，不嘻嘻。  
其实核心要点在于：题目给出的不等式是乘积形式，需要取对数转化成加法形式。然后二分答案就行。  
请不要像我这个~~弱智~~一样把题目给的不等式看错，然后白搭一上午。  
由于这道题只需要判断不等式是否成立，最短路和最长路都可以，具体请看我的提交记录，这里贴的代码是最短路。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
	int v;
	double w;
	int tp;
	node(int i,double j,int k): v(i),w(j),tp(k){}
};
vector<node> e[1005];
double dis[1005];
int cnt[1005];
bool inq[1005];
bool spfa(double T,int n){
	for(register int i=0;i<=n+1;i++){
		dis[i]=0x3f3f3f3f;
		inq[i]=0;
		cnt[i]=0;
	}
	dis[n+1]=0;
	inq[n+1]=1;
	queue<int> q;
	q.push(n+1);
	while(!q.empty()){
		int t=q.front();
		q.pop();
		inq[t]=0;
		for(auto i:e[t]){
			register double w=i.w;
			if(i.tp==1){
				w=-log2(i.w-T);
			}
			if(i.tp==2){
				w=log2(i.w+T);
			}
			if(dis[t]+w<dis[i.v]){
				cnt[i.v]=cnt[t]+1;
				if(cnt[i.v]>=n+2){
					return true;
				}
				dis[i.v]=dis[t]+w;
				if(!inq[i.v]){
					inq[i.v]=1;
					q.push(i.v);
				}
				
			}
		}
	}
	return false;
}
int main(){
	register int n,s,t,o,a,b;
	register double ans=0,l=0,r=15.0,k,mid;
	scanf("%d%d%d",&n,&s,&t);
	for(register int i=1;i<=s;i++){
		scanf("%d%d%d%lf",&o,&a,&b,&k);
		if(o==1){
			e[a].emplace_back(node(b,k,1));
			r=min(r,k);
		}
		if(o==2){
			e[a].emplace_back(node(b,k,2));
		}
	}
	for(register int i=1;i<=t;i++){
		scanf("%d%lf",&a,&k);
		e[a].emplace_back(node(0,-log2(k),3));
		e[0].emplace_back(node(a,log2(k),3));
	}
	for(register int i=0;i<=n;i++){
		e[n+1].emplace_back(node(i,0,3));
	}
	if(!spfa(0,n)){
		printf("-1\n");
		return 0;
	}
	while(r-l>1e-5){
		mid=(r+l)/2.0;
		if(spfa(mid,n)){
			ans=mid;
			l=mid+1e-5;
		}
		else{
			r=mid-1e-5;
		}
	}
	printf("%.6lf\n",ans);
	return 0;
} 
```
### [P4878 [USACO05DEC] Layout G](https://www.luogu.com.cn/problem/P4878)
一道不能再简单的差分约束。  
但我为什么做了一下午呢？  
> 1. 认认真真看了链式前向星的写法（有时候 STL 的邻接表删边麻烦，需要 vector<node> ().swap(e[i])，但是链式前向星只需要把 tot 置为 0。
> 2. 学了快读快写，发现这玩意是真的特别简单。
> 3. 学了 spfa 的 slf 和 lll 优化。虽然那个博主（[SPFA的两种优化方法——SLF和LLL](https://blog.csdn.net/zhouchangyu1221/article/details/90549195)）说两个加起来时间更快，实际上人不能太贪心，lll 真的不稳定，一写就 TLE，还是只写 slf 吧。
> 4. ++i 比 i++ 性能要好，似乎是因为 ++i 是直接返回 i+1 的结果，但 i++ 还要创建一个临时变量什么的，具体见[采坑记录-C++关于++i，i++，i=i+1，i+=1之间的区别于性能分析](https://blog.csdn.net/lzh824359508/article/details/118142815)，话说我一直把这个“踩坑”看成了“采访”……
> 5. register 虽然说（[【关键字】register 使用总结](https://blog.csdn.net/m0_51064412/article/details/129450995)）是编译器都自带这个，但我还是准备在循环的变量 i 前加这个。
> 6. 好不容易慢悠悠写完了自己满意的代码，自信一交，结果发现这道题有几个坑点……
差分约束一定要注意有关相邻的隐藏条件，比如 $s_i - s_{i-1} \ge 0$ 之类的！！！！还要建立超级源点，以防从起点 1 遍历不到其他地方而判断不到负环。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=20005;
struct node{
	int to,next,w;
}e[N];
int head[N],dis[N],cnt[N];
bool inq[N];
inline void adde(int u,int v,int w,int &tot){
	e[++tot].to=v;
	e[tot].w=w;
	e[tot].next=head[u];
	head[u]=tot;
}
inline int read(){
	int st=1,x=0;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (st=-1);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		x=(x<<3)+(x<<1)+(c^48);
		c=getchar();
	}
	return (st==1?x:-x);
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);	
	}
	putchar(x%10+48);
}
inline int spfa(int ss,int &n){
	memset(dis,0x3f,sizeof(dis));
	memset(cnt,0,sizeof(cnt));
	memset(inq,0,sizeof(inq));
	deque<int> q;
	dis[ss]=0;
	inq[ss]=1;
	int cur;
	q.emplace_back(ss);
	while(!q.empty()){
		cur=q.front();
		q.pop_front();
		inq[cur]=0;
		for(register int i=head[cur];i;i=e[i].next){
			if(dis[cur]+e[i].w<dis[e[i].to]){
				cnt[e[i].to]=cnt[cur]+1;
				if(cnt[e[i].to]>n){
					return -1;
				}
				dis[e[i].to]=dis[cur]+e[i].w;
				if(!inq[e[i].to]){
					inq[e[i].to]=1;
					if(!q.empty() && dis[e[i].to]<q.front()){
						q.emplace_front(e[i].to);
					}
					else{
						q.emplace_back(e[i].to);
					}
				}
			}
		}
	}
	if(dis[n]==0x3f3f3f3f) return -2;
	return dis[n];
}
int main(){
	int n=read(),ml=read(),md=read(),a,b,d,tot=0,ans;
	for(register int i=1;i<=ml;++i){
		a=read(),b=read(),d=read();
		adde(a,b,d,tot);
	}
	for(register int i=1;i<=md;++i){
		a=read(),b=read(),d=read();
		adde(b,a,-d,tot);
	}
	for(register int i=1;i<=n;++i){
		adde(0,i,0,tot);
		if(i>1) adde(i,i-1,0,tot);
	}
	write(spfa(0,n)==-1?-1:spfa(1,n));
	return 0;
}
```
## 2025.3.11
### [CF241E Flights](https://www.luogu.com.cn/problem/CF241E)
说实话第一眼看这道题感觉是绿或者蓝，如果出题人比较癫还可能是黄，但没想到这成为了**我的第二道紫题**，没想到的是这玩意居然还是差分约束。  
首先要删掉与点 1 和 点 n 无关的边。这里是建正图和建反图（~*写链式前向星好累……STL 终究是我的白月光啊，我准备写一会儿链式前向星保证我会了后就回用 STL*~）然后跑两遍 dfs，再重新建图，确保新图都与 1 和 n 有关。  
题目所求可以转化为 1 到 $v$ 的路径长减去 1 到 $u$ 的路径长，即 $dis_v - dis_u$。因为我们可以推出一个性质：1 到任意一点 $x$ 的所有路径长应当相同。  
从 $1 \le ans_i \le 2$ 看出可以用差分约束。最长路最短路都一样，因为最小值都相等。  

```cpp
#include<bits/stdc++.h>
using namespace std;
const int M=200005,N=200005;
struct node{
	int u,to,ne,w;
}e[M],g[M],E[M];
int head1[M],head2[M],dis[N],head3[M],cnt[N],from[M],to[M];
bool vis1[N],vis2[N],vis[N];
bool inq[N];
inline int read(){
	int st=1,s=0;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (st=-st);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<3)+(s<<1)+(c^48);
		c=getchar();
	}
	return (st==-1?-s:s);
} 
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
inline void adde1(int u,int v,int &tot){
	e[++tot].to=v;
	e[tot].ne=head1[u];
	e[tot].u=u;
	head1[u]=tot;
}
inline void adde2(int u,int v,int &tot){
	g[++tot].to=v;
	g[tot].ne=head2[u];
	g[tot].u=u;
	head2[u]=tot;
}
inline void adde3(int u,int v,int w,int &tot){
	E[++tot].to=v;
	E[tot].ne=head3[u];
	E[tot].u=u;
	E[tot].w=w;
	head3[u]=tot;
}
void dfs1(int ss,int zz){
	if(ss==zz || vis1[ss]){
		return;
	}
	vis1[ss]=1;
	for(register int i=head1[ss];i;i=e[i].ne){
		dfs1(e[i].to,zz);
	}
}
void dfs2(int ss,int zz){
	if(ss==zz || vis2[ss]){
		return;
	}
	vis2[ss]=1;
	for(register int i=head2[ss];i;i=g[i].ne){
		dfs2(g[i].to,zz);
	}
}
bool spfa(int ss,int zz){
	memset(dis,0x3f,sizeof(dis));
	dis[ss]=0,inq[ss]=1;
	deque<int> q;
	q.emplace_back(ss);
	while(!q.empty()){
		int cur=q.front(),v;
		q.pop_front();
		inq[cur]=0;
		for(register int i=head3[cur];i;i=E[i].ne){
			v=E[i].to;
			if(dis[cur]+E[i].w<dis[v]){
				cnt[v]=cnt[cur]+1;
				if(cnt[v]>zz){
					return false;
				}
				dis[v]=dis[cur]+E[i].w;
				if(!inq[v]){
					inq[v]=1;
					if(!q.empty() && dis[v]<=q.front()){
						q.emplace_front(v);
					}
					else{
						q.emplace_back(v);
					}
				}
				
			}
		}
	}
	return true;
}
int main(){
	int n=read(),m=read(),tot1=0,tot2=0,tot3=0;
	for(register int i=1;i<=m;++i){
		from[i]=read(),to[i]=read();
		adde1(from[i],to[i],tot1);
		adde2(to[i],from[i],tot2);
	}
	dfs1(1,n);
	dfs2(n,1);

//	for(int i=1;i<=n;++i){
//		cout<<vis[i]<<endl;
//	}
	for(register int i=1;i<=n;++i){
		vis[i]=vis1[i]&vis2[i];
	}
	vis[1]=vis[n]=1;	
	for(register int i=1;i<=m;++i){
		if(vis[e[i].u] && vis[e[i].to]){
			adde3(e[i].u,e[i].to,2,tot3);
			adde3(e[i].to,e[i].u,-1,tot3);
		}
	}
	if(spfa(1,n)){
		printf("Yes\n");
//		for(int i=1;i<=n;i++){
//			cout<<i<<' '<<dis[i]<<endl;
//		}
		for(register int i=1;i<=m;++i){
			if(vis[from[i]] && vis[to[i]]){
				write(dis[to[i]]-dis[from[i]]);
				putchar('\n');
			}
			else{
				putchar('1');
				putchar('\n');
			}
		}
	}
	else{
		printf("No\n");
	}
	return 0;
}
```
## 2025.3.15
十二十三号去*~春游~*劳动实践了，所以没咋做题，不过玩得还是蛮开心的。
### [AT_abc245_e [ABC245E] Wrapping Chocolate](https://www.luogu.com.cn/problem/AT_abc245_e)
一道二维权衡贪心问题，其实我才做过类似的但我没想起来……主要是先通过排序确定一维最优再决策第二维。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
struct node{
	int l,w;
	bool opt;
	friend bool operator <(const node &i,const node &j){
		if(i.l==j.l){
			if(i.w==j.w){
				return i.opt<j.opt;
			}
			return i.w>j.w;
		}
		return i.l>j.l;
	}
}a[500005];
multiset<int> s;
signed main(){
	int n,m;
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=n;++i){
		scanf("%lld",&a[i].l);
		a[i].opt=1;
	}
	for(int i=1;i<=n;++i){
		scanf("%lld",&a[i].w);
	}
	for(int i=1;i<=m;++i){
		scanf("%lld",&a[n+i].l);
	}
	for(int i=1;i<=m;++i){
		scanf("%lld",&a[i+n].w);
	}
	sort(a+1,a+1+n+m);
	for(int i=1;i<=n+m;++i){
		if(!a[i].opt){
			s.insert(a[i].w);
		}
		else{
			if(s.empty()){
				printf("No\n");
				return 0;
			}
			multiset<int>::iterator pos=s.lower_bound(a[i].w);
			if(!s.empty() && pos!=s.end()){
				s.erase(pos);
			}
			else{
				printf("No\n");
				return 0;
			}
		}
	}
	printf("Yes\n");
	return 0;
}
```
### [AT_abc245_f [ABC245F] Endless Walk](https://www.luogu.com.cn/problem/AT_abc245_f)  
法一：tarjan 缩点，建反图后，对所有环上的点和能到环上的点计数。  
法二：拓扑排序后，剩在队列的点就是与环有关的点。  

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int s=0,st=1;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (st=-1);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<1)+(s<<3)+(c^48);
		c=getchar();
	}
	return (st==1?s:-s);
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
const int M=200005;
struct node{
	int to,ne;
}e[M];
int head[M],ru[M];
inline void adde(int u,int v,int &tot){
	e[++tot].to=v;
	e[tot].ne=head[u];
	head[u]=tot;
}
int main(){
	int n=read(),m=read(),tot=0,t,ans=0;
	queue<int> q;
	for(int i=1;i<=m;++i){
		int u=read(),v=read();
		adde(v,u,tot);
		ru[u]++;
	}
	for(int i=1;i<=n;++i){
		if(!ru[i]){
			q.push(i);
		}
	}
	while(!q.empty()){
		t=q.front();
		q.pop();
		for(int i=head[t];i;i=e[i].ne){
			--ru[e[i].to];
			if(!ru[e[i].to]){
				q.push(e[i].to);
			}
		}
	}
	for(int i=1;i<=n;++i){
		if(ru[i]){
			++ans;
		}
	}
	write(ans);
	return 0;
}
```

法三：记忆化搜索（王子鑫代码）。 

```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int> map1[200005];
int a[200005]={},b[200005],k,c[200005];
int dfs(int x){
	if(b[x]==2){
		a[x]=1;
		return 1;
	}
	if(a[x]==1){
		return 1;
	}
	if(c[x]){
		return a[x];
	}
	bool j=0;
	for(int i=0;i<map1[x].size();i++){
		b[map1[x][i]]++;
		j|=dfs(map1[x][i]);
		c[map1[x][i]]=1;
		b[map1[x][i]]--;
		if(j==1){
			a[x]=1;
			return 1;
		}
	}
	c[x]=1;
	return 0;
}
int main(){
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=m;i++){
    	int c,x;
    	cin>>c>>x;
    	map1[c].push_back(x);
	}
	for(int i=1;i<=n;i++){
		if(a[i]==0){
			k=i;
			b[i]++;
			dfs(i);	
			b[i]--;
		}
	}
	int sum=0;
	for(int i=1;i<=n;i++){
		sum+=a[i];
	}
	cout<<sum;
    return 0;
}

```
## 2025.3.16
### [P1007 独木桥](https://www.luogu.com.cn/problem/P1007)
一道简单的贪心。但是一定要注意**边界条件**和**特殊位置**！！  
我倒是跟题解做得不一样，我是二分，题解是随时更新答案好像。  

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (f=-f);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<3)+(s<<1)+(c^48);
		c=getchar();
	}
	return (f==-1?-s:s);
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
int a[5005];
int main(){
	int l=read(),n=read(),posl,posr;
	for(register int i=1;i<=n;++i){
		a[i]=read();
	}
	sort(a+1,a+1+n); 
	posr=lower_bound(a+1,a+1+n,(l+1)>>1)-a;
	if(posr==n+1){
		write(a[n]);
	}
	else write(max(l-a[posr]+1,a[posr-1]));
	putchar(' ');
	if(n==0) putchar('0');
	else write(max(a[n],l-a[1]+1));
	return 0;
}
```
## 2025.3.20
### [P3387 【模板】缩点](https://www.luogu.com.cn/problem/P3387)  
呜呜呜塔扬，我终于还是会了你的缩点啊！  
然而其实就是 dfs，取 min 是因为怕前向边。  
[这是一篇讲得超级详细的博客文章](https://blog.csdn.net/qaqwqaqwq/article/details/119884138)。  
这个地方其实可以一边拓扑一边转移的，但是我看了第二篇题解所以……咳咳。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
inline int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (f=-f);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<3)+(s<<1)+(c^48);
		c=getchar();
	}
	return (f==-1?-s:s);
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
const int N=200005;
int n,m,num,col,ans,tot;
int a[N],co[N],low[N],dfn[N],val[N],from[N],to[N],dp[N],ru[N],nums[N];
vector<int> g[N],e[N],h[N];
stack<int> stk;
void Tarjan(int x){
	dfn[x]=++num;
	low[x]=dfn[x];
	stk.push(x);
	for(rint i:e[x]){
		if(!dfn[i]){
			Tarjan(i);
			low[x]=min(low[x],low[i]);
		}
		else if(!co[i]){
			low[x]=min(low[x],dfn[i]);
		}
	}
	if(low[x]==dfn[x]){
		co[x]=++col;
		while(!stk.empty() && stk.top()!=x){
			co[stk.top()]=col;
			stk.pop();
		}
		stk.pop();
	}
}
inline void tuopu(){
	queue<int> q;
	for(rint i=1;i<=col;++i){
		if(!ru[i]){
			q.push(i);
		}
	}
	while(!q.empty()){
		nums[++tot]=q.front();
		q.pop();
		for(rint i:g[nums[tot]]){
			--ru[i];
			if(!ru[i]) q.push(i); 
		}
	}
}
int main(){
	n=read(),m=read();
	for(rint i=1;i<=n;++i){
		a[i]=read();
	}
	for(rint i=1;i<=m;++i){
		from[i]=read(),to[i]=read();
		e[from[i]].emplace_back(to[i]); 
	}
	for(rint i=1;i<=n;++i){
		if(!dfn[i]) Tarjan(i);
	}
	for(rint i=1;i<=n;++i){
		val[co[i]]+=a[i];
	}
	for(rint i=1;i<=m;++i){
		int u=from[i],v=to[i];
		if(co[u]!=co[v]){
			g[co[u]].emplace_back(co[v]);
			h[co[v]].emplace_back(co[u]);
			++ru[co[v]];
		}
	}
	tuopu();
	for(rint i=1;i<=col;++i){
		dp[nums[i]]=val[nums[i]];
		for(rint j:h[nums[i]]){
			dp[nums[i]]=max(dp[nums[i]],dp[j]+val[nums[i]]);
		}
	}
	for(rint i=1;i<=col;++i){
		ans=max(ans,dp[i]);
	}
	write(ans);
	return 0;
}
```
## 2025.3.22
久违的模拟赛：[[C] 初2023级模拟测试16](https://junior.local.cwoi.com.cn:8443/contest/C324)，最终得分：(271/400)，排名：(8/26)。这里面有坑点也有遗憾，三道题都挺有意义的。  
### [B 【0322 初2023D】修改数字](https://junior.local.cwoi.com.cn:8443/contest/C324/problem/B)
这道题第一反应是贪心，第一位不是九的就全体跟着加到 9，然后再用条件 2。  
但是陈迪欧一己之力 hack掉全班，比如：780。我当时考虑到了一种 hack 的情况但我只当特殊情况处理。所以正解应该是从 0 到 9 枚举一起加的情况，再找到不是 9 的第一位加一。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
inline int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (f=-f);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<3)+(s<<1)+(c^48);
		c=getchar();
	}
	return (f==-1?-s:s);
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
int a[100005];
int main(){
	string s,ans,s1;
	cin>>s1;
	ans=s1;
	s=s1;
	int n=s.size(),f=0;
	for(rint i=0;i<=9;++i){
		s=s1;
		f=-1;
		for(rint j=0;j<n;++j){
			s[j]=(s[j]-48+i)%10+48;
			if(f==-1 && s[j]!='9'){
				f=j;
			}
		}
		if(f!=-1) s[f]=(s[f]-48+1)%10+48;
		//cout<<s<<endl;
		ans=max(ans,s);
	}
	cout<<ans;
	return 0;
}

```
### [C 【0322 初2023D】学习除法](https://junior.local.cwoi.com.cn:8443/contest/C324/problem/C)
先推式子。我们设 $p$ 为满足答案的除数之积，那么问题就转化成了满足 $\lfloor \frac{x}{y} \rfloor \le y$ 的 $p$ 的最小值。为什么是最小值？因为观察后文的 dp 数组可以发现 $p$ 花费是单调不递减的，当 $p$ 越小，dp 数组答案越小。由 $x$、$p$、$y$ 是正整数和下取整的性质可以得到：  

$$\lfloor \frac{x}{p} \rfloor \le y$$
$$\frac{x}{p} \lt y+1$$
$$p \gt \frac{x}{y+1}$$
$$p \ge \frac{x}{y+1} +1$$

一道 dp。显然当 $i$ 都能使 $x \le y$，那么 $j(i \lt j)$ 一定能使 $x \le y$。我们设 $dp_i$ 表示除数乘积为 $i$ 的最小花费，那么 $dp_j \gets \min(dp_i,dp_j)$，又有 $dp_{i \times j} \gets dp_i + dp_j$，最后查询的时候输出 $dp_{\frac{x}{y+1}+1}$，这道题就做出来了。 

这里的时间复杂度算起来有点魔幻，那个双层循环看着是$\mathcal{O}(N^2)$ 其实是 $\mathcal{O}(N \times \log N)$，最后总的时间复杂度是 $\mathcal{O}(N \cdot \log N + Q)$。  

思维过程有点乱，毕竟不是考场想出来的。我觉得比较重要的有两点：第一，需要知道前文“显然的性质”，然后根据这个单调性推出答案；第二，需要知道 dp 转移方程和有关调和级数的时间复杂度。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rint register int
inline int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (f=-f);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<3)+(s<<1)+(c^48);
		c=getchar();
	}
	return (f==-1?-s:s);
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
const int N=1e5;
int a[N+5],b[N+5];
signed main(){
//	freopen("div.in","r",stdin);
//	freopen("div.out","w",stdout);
	int n=read(),q=read();
	memset(a,0x3f,sizeof(a));
	for(rint i=1;i<=n;++i){
		a[i]=read();
	}
	for(rint i=n-1;i>=1;--i){
		a[i]=min(a[i],a[i+1]);
	}	
	for(rint i=1;i<=N;++i){
		for(rint j=1;i*j<=N;++j){
			a[i*j]=min(a[i*j],a[i]+a[j]);
		}
	}
	for(rint i=N-1;i>=1;--i){
		a[i]=min(a[i],a[i+1]);
	}
	a[1]=0;
	while(q--){
		int x=read(),y=read();
		write(a[x/(y+1)+1]);
		putchar('\n');//(x+y-1)/y
	}
	return 0;
}
```
### [D 【0322 初2023D】坏子串](https://junior.local.cwoi.com.cn:8443/contest/C324/problem/D)
这道题赛时我想 dp ~死也~没想出来，但是有点接近了。  

算是有 dp 的思想吧，也可能是贪心，但更像正解的模拟。

观察到数据范围：$n \le 5 \times 10^6$，时间限制是两秒，那么可行的算法时间复杂度只有：  

1. $\mathcal{O}(N)$
2. $\mathcal{O}(N \times \log_2 N)$
3. $\mathcal{O}(N \times 26)$，其中 26 是符号集的元素数，即 26 个小写字母。

第一点和第二点考场上没想出来，正解是第三点。  

我们还是先固定一个端点（这里什么端点都可以，为了方便我们固定右端点），这里线性扫描的时间复杂度已经是 $\mathcal{O}(N)$ 了，我们还能进行什么操作呢？  

我们统计对于右端点为 $i$，字符串内字符 $opt$ 只出现一次的坏子串的数量。请注意，这里不能让 $opt$ 为左端点，这样会多解或漏解（*~考场的血泪教训啊~*）。左端点是什么的时候可以满足 $opt$ 只出现一次呢？这里很容易想到统计 $opt$ 上次出现的位置 $l$ 和上上次出现的位置 $r$，那么 $(l,r]$ 就是满足条件的左端点区间。  

统计完可行左端点区间就已经 $\mathcal{O}(N \times 26)$ 了，但是区间还有可能重复怎么办？我们需要取区间并。对这 26 个区间的左端点排序（右端点也行，做法略微不同），我们对当前区间进行一个拓展，如果遍历到的区间有点包含在当前区间里，那么对两者的右端点取 max，确保当前区间可以覆盖所有相交的区间；如果遍历到的区间与当前区间不相交，那么统计当前区间长度，然后把当前区间改为那个遍历到的区间。  

区间合并的复杂度是 $\mathcal{O}(26)$，所以最后的时间复杂度还是 $\mathcal{O}(N \times 26)$。  

最后的最后，如果决定把变量定义在外面，一定要注意初始化呜哇！！！

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
#define PII pair<int,int> 
const int N=5e6+5;
int pos[28][2];//上上一个 上一个 
PII ra[28];
char a[N];
inline void Swap(int &a,int &b){
	a^=b;
	b^=a;
	a^=b;
}
int main(){
	string s;
	cin>>s;
	int n=s.size(),ans=0,flag,ansl=0,ansr=-1,l,r;	
	for(rint i=0;i<n;++i){
		a[i+1]=s[i];
	}
	for(rint i=1;i<=n;++i){
		ansl=0,ansr=-1;
		flag=a[i]-'a'+1;
		Swap(pos[flag][0],pos[flag][1]);
		pos[flag][1]=i;
		for(rint j=1;j<=26;++j){
			ra[j]=make_pair(pos[j][0]+1,pos[j][1]);
		}
		sort(ra+1,ra+27);
		for(rint j=1;j<=26;++j){
			l=ra[j].first,r=ra[j].second;
			if(l==1 && r==0) continue;
			//cout<<i<<' '<<l<<' '<<r<<endl;
			if(ansl==0){
				ansl=l,ansr=r;
			}
			if(l<=ansr){
				ansr=max(ansr,r);
			}
			else{
				ans+=ansr-ansl+1;
				ansr=r,ansl=l;
			}
		}
		ans+=ansr-ansl+1;
	}
	cout<<ans;
	return 0;
}
//abba
```

## 2025.3.23
### [P3275 [SCOI2011] 糖果](https://www.luogu.com.cn/problem/P3275)
询问了吴玥桐州，有以下几个问题：
- 即使是超级源点，在 Tarjan 中也有编号，所以要 col[0]。
- dijkstra 跑不了最长路，DAG 可以拓扑+DP跑最短路最长路，建议找时间好好看一下这些最短路的原理。
- 当超级源点有实际意义时，不能把它当作超级源点。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
#define PII pair<int,int>  
inline int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (f=-f);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<3)+(s<<1)+(c^48);
		c=getchar();
	}
	return (f==-1?-s:s);
}
inline void write(long long x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
const int N=1e5+10;
struct node{
	int v,w;
	node(int x,int y): v(x),w(y){}
};
int n,m,colors,times;
long long ans;
int dfn[N],low[N],col[N],dis[N],cnt[N];
bool vis[N];
vector<node> e[N],g[N];
stack<int> stk;
queue<int> q;
void Tarjan(int u){
	dfn[u]=++times;
	low[u]=dfn[u];
	stk.push(u);
	for(auto i:e[u]){
		if(!dfn[i.v]){
			Tarjan(i.v);
			low[u]=min(low[u],low[i.v]);
		}
		else if(!col[i.v]){
			low[u]=min(low[u],dfn[i.v]);
		}
	}
	if(low[u]==dfn[u]){
		col[u]=++colors;
		++cnt[colors];
		while(!stk.empty() && stk.top()!=u){
			col[stk.top()]=colors;
			stk.pop();
			++cnt[colors];
		}
		stk.pop();
	}
}
inline void spfa(){
	memset(vis,0,sizeof(vis));
	memset(dis,-0x3f,sizeof(dis));
	q.push(col[0]);
	dis[col[0]]=0;
	vis[col[0]]=1;
	while(!q.empty()){
		int t=q.front();
		q.pop();
		vis[t]=0;
		for(auto i:g[t]){
			if(dis[i.v]<dis[t]+i.w){
				dis[i.v]=dis[t]+i.w;
				if(!vis[i.v]){
					q.push(i.v);
					vis[i.v]=1;
				}
			}
		}
	}
}
int main(){
	n=read(),m=read();
	for(rint i=1;i<=m;++i){
		int o=read(),u=read(),v=read();
		if(o==1){
			e[v].emplace_back(node(u,0));
			e[u].emplace_back(node(v,0));
		}
		else if(o==2){
			e[u].emplace_back(node(v,1));
		}
		else if(o==3){
			e[v].emplace_back(node(u,0));
		}
		else if(o==4){
			e[v].emplace_back(node(u,1));
		}
		else{
			e[u].emplace_back(node(v,0));
		}
	}
	for(rint i=1;i<=n;++i){
		e[0].emplace_back(node(i,1));
	}
	Tarjan(0);
	for(rint i=0;i<=n;++i){
		for(auto j:e[i]){
			if(col[i]==col[j.v] && j.w==1){
				write(-1ll);
				return 0;
			}
			if(col[i]!=col[j.v]){
				g[col[i]].emplace_back(node(col[j.v],j.w));
			}
		}
	}
	spfa();
	for(rint i=1;i<=colors;++i){
		ans+=1ll*cnt[i]*dis[i];
	}
	write(ans);
	return 0;
}
```
这里因为是 DAG 可以用拓扑+dp 来做，贴一下代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
#define PII pair<int,int>  
inline int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (f=-f);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<3)+(s<<1)+(c^48);
		c=getchar();
	}
	return (f==-1?-s:s);
}
inline void write(long long x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
const int N=1e5+10;
struct node{
	int v,w;
	node(int x,int y): v(x),w(y){}
};
int n,m,colors,times;
long long ans;
int dfn[N],low[N],col[N],dis[N],cnt[N],ru[N];
bool vis[N];
vector<node> e[N],g[N];
stack<int> stk;
queue<int> q;
void Tarjan(int u){
	dfn[u]=++times;
	low[u]=dfn[u];
	stk.push(u);
	for(auto i:e[u]){
		if(!dfn[i.v]){
			Tarjan(i.v);
			low[u]=min(low[u],low[i.v]);
		}
		else if(!col[i.v]){
			low[u]=min(low[u],dfn[i.v]);
		}
	}
	if(low[u]==dfn[u]){
		col[u]=++colors;
		++cnt[colors];
		while(!stk.empty() && stk.top()!=u){
			col[stk.top()]=colors;
			stk.pop();
			++cnt[colors];
		}
		stk.pop();
	}
}
inline void tuopu(){
	for(rint i=0;i<=colors;++i){
		if(!ru[i]){
			q.push(i);
		}
	}
	while(!q.empty()){
		int t=q.front();
		q.pop();
		for(auto i:g[t]){
			dis[i.v]=max(dis[i.v],dis[t]+i.w);
			--ru[i.v];
			if(!ru[i.v]){
				q.push(i.v);
			}
		}
	}
}
int main(){
	n=read(),m=read();
	for(rint i=1;i<=m;++i){
		int o=read(),u=read(),v=read();
		if(o==1){
			e[v].emplace_back(node(u,0));
			e[u].emplace_back(node(v,0));
		}
		else if(o==2){
			e[u].emplace_back(node(v,1));
		}
		else if(o==3){
			e[v].emplace_back(node(u,0));
		}
		else if(o==4){
			e[v].emplace_back(node(u,1));
		}
		else{
			e[u].emplace_back(node(v,0));
		}
	}
	for(rint i=1;i<=n;++i){
		e[0].emplace_back(node(i,1));
	}
	Tarjan(0);
	for(rint i=0;i<=n;++i){
		for(auto j:e[i]){
			if(col[i]==col[j.v] && j.w==1){
				write(-1ll);
				return 0;
			}
			if(col[i]!=col[j.v]){
				g[col[i]].emplace_back(node(col[j.v],j.w));
				++ru[col[j.v]];
			}
		}
	}
	tuopu();
	for(rint i=1;i<=colors;++i){
		ans+=1ll*cnt[i]*dis[i];
	}
	write(ans);
	return 0;
}
```
## 2025.3.27
### [P2474 [SCOI2008] 天平](https://www.luogu.com.cn/problem/P2474)
千真万确の**第二道紫题**，感觉挺难的应该不至于降蓝吧……  

这道题**不能**对每一个点（$i$ 和 $j$ 的大小关系）作差分约束，这样每个点的最大值是 3，最小值是 1，相当于废话。  

然后又开始快乐推式子。我们这里细讲**大于**的情况，即 $i + j \gt A + B$（其中 $i$、$j$ 是两个不同的砝码重量且 $i,j \ne A,B$），可以得到 $i - A \gt B - j$。只要当 $i - A$ 的最大值大于 $B - j$，情况就可能成立，可以作为答案计数。  

到这里已经非常明显，因为 $a_i$ 只可能是 1、2、3，有：

1. 当 $i>j$，则 $(i-j)_{\max}=3-1=2$，$(i-j)_{\min}=2-1=1$。
2. 当 $i<j$，则 $(i-j)_{\max}=1-2=-1$，$(i-j)_{\min}=1-3=-2$。这里注意 max 和 min 不要搞反了，不然会收获负环一枚。
3. 当 $i=j$，则 $(i-j)_{\max}=0$，$(i-j)_{\min}=0$。
4. 当 $i \dots j$，即 $\texttt{?}$，则 $(i-j)_{\max}=3-1=2$，$(i-j)_{\min}=1-3=-2$。

依此建图再差分约束，求两两最短路和最长路即可。坑点：第一，最长路对应最小值，最短路对应最大值，不要弄反；第二，计算答案要切忌重复和漏解；第三，$A$ 到 $i$ 和 $j$ 到 $B$，起点终点顺序不要弄反，但 $i$ 和 $j$ 可互换。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int 
inline int read(){
	int s=0,st=1;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (st=-st);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<3)+(s<<1)+(c^48);
		c=getchar();
	}
	return (st==1?s:-s);
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
int e[55][55],g[55][55],dis1[55][55],dis2[55][55],cnt1[55],cnt2[55];
bool inq1[55],inq2[55];
inline void floyd(int &n){
	for(rint k=1;k<=n;++k){
		for(rint i=1;i<=n;++i){
			for(rint j=1;j<=n;++j){
				dis1[i][j]=max(dis1[i][j],dis1[i][k]+dis1[k][j]);
				dis2[i][j]=min(dis2[i][j],dis2[i][k]+dis2[k][j]);
			}
		}
	}
}
int main(){
	int n,A,B,ans1=0,ans2=0,ans3=0;
	cin>>n>>A>>B;
	for(rint i=1;i<=n;++i){
		for(rint j=1;j<=n;++j){
			char c;
			cin>>c;
			if(c=='=' || i==j) e[i][j]=e[j][i]=g[i][j]=g[j][i]=0;
			else if(c=='+') e[j][i]=-2,e[i][j]=1,g[i][j]=2,g[j][i]=-1;
			else if(c=='-') e[j][i]=1,e[i][j]=-2,g[i][j]=-1,g[j][i]=2;
			else if(c=='?') e[j][i]=-2,e[i][j]=-2,g[i][j]=2,g[j][i]=2;
		}
	}
	for(rint i=1;i<=n;++i){
		for(rint j=1;j<=n;++j){
			dis1[i][j]=e[i][j];
			dis2[i][j]=g[i][j];
		}
	}
	/*
	for(rint i=1;i<=n;++i){
		for(rint j=1;j<=n;++j){
			cout<<dis1[i][j]<<' ';
		}
		cout<<endl;
	}
	*/
	floyd(n);
	/*
	for(rint i=1;i<=n;++i){
		for(rint j=1;j<=n;++j){
			cout<<dis1[i][j]<<' ';
		}
		cout<<endl;
	}
	*/
	for(rint i=1;i<=n;++i){
		if(i==A || i==B) continue;
		for(rint j=i+1;j<=n;++j){
			if(j==A || j==B) continue;
			if(dis1[A][i]>dis2[j][B] || dis1[A][j]>dis2[i][B]){
				++ans1;
				//cout<<i<<' '<<j<<endl;
			}
			if(dis2[A][i]<dis1[j][B] || dis2[A][j]<dis1[i][B]){
				++ans2;
			}
			if((dis1[A][i]==dis1[j][B] && dis2[A][i]==dis2[j][B] && dis1[A][i]==dis2[A][i]) || (dis1[A][j]==dis2[A][j] && dis1[i][B]==dis2[i][B] && dis1[A][j]==dis2[i][B])){
				++ans3;
			}
		}
	}
	cout<<ans1<<' '<<ans3<<' '<<ans2<<endl;
	return 0;
} 
```
### [AT_abc282_f [ABC282F] Union of Two Sets](https://www.luogu.com.cn/problem/AT_abc282_f)
很少做交互题，有一点迷惑。  
关于集合，最开始并查集，后来发现并查集只能 union，不能反过来查询。   
看了题解，可以用 st 表，毕竟 TA 也可以解决相交区间并的问题。  
因为 st 表最后一步是```f[l][lg[r-l+1]]```和```f[r-(1<<lg[r-l+1])+1][lg[r-l+1]]```两个的合并，$L$ 和 $R$ 又都小于等于 $N$，所以我们就可以对于每一个 $i$ $(1 \le i \le N)$作为左端点，$\mathcal{O}(\log N)$ 地输出所有右端点小于等于 $i+ 2^{R-L+1}$的区间，这样可以保证最后查询的时候一定有这样两个区间满足答案。  
感觉对 st 表的理解加深了呢……  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rint register int
int lg[4005],f[4005][13];
int main(){
	int n,m=0,l,r,q;
	cin>>n;
	lg[0]=1;
	for(rint i=1;i<=n;++i){
		lg[i]=lg[i>>1]+1;
	}
	for(rint j=0;j<=lg[n];++j){
		for(rint i=1;i+(1<<j)-1<=n;++i){
			f[i][j]=++m;
		}
	}
	cout<<m<<endl;
	cout.flush();
	for(rint j=0;j<=lg[n];++j){
		for(rint i=1;i+(1<<j)-1<=n;++i){
			cout<<i<<' '<<i+(1<<j)-1<<endl;
			cout.flush();
		}
	}
	cin>>q;
	while(q--){
		cin>>l>>r;
		cout<<f[l][lg[r-l+1]]<<' '<<f[r-(1<<lg[r-l+1])+1][lg[r-l+1]]<<endl;
		cout.flush();
	}
	return 0;
}
```
## 2025.3.29
### [P11267 【MX-S5-T1】王国边缘](https://www.luogu.com.cn/problem/P11267)
其实这只是一道绿题，还挺简单的 st 表，但我做了一整天，桑心了。但是最开始想的和写出来的代码和正解已经八九不离十了，*~~骄傲~~*。  

这种跳一跳问题且数据规模很大，一般都是以倍增为基础的 dp。  

最开始我定义 $dp_{i,j}$ 表示以 $i$ 为起点走 $2^j$ 步的终点，那么转移方程就是 $dp_{i,j} \gets dp_{dp_{i,j-1},j-1}$，但是这里的 $dp_{i,j-1}$很大，要 [RE](https://www.luogu.com.cn/record/210658819) 啊，怎么办？于是我用起点加走多少格的形式，把转移方程改成了：```dp[i][j]=(dp[i][j-1]+dp[ModN(dp[i][j-1])][j-1]-ModN(dp[i][j-1]))%Mod;```。  

当时我用这个转移方程改了很久，有最高分 [50](https://www.luogu.com.cn/record/210748713) 分的好成绩。其实这个定义根本是错的。因为模了 $n$ 终点和起点不一定保证在同一个循环 $n$ 内，这样就可能会出现负数或其它错误，更何况这个转移方程还忘记给起点模 $n$。  

看了题解，我们需要将最初的定义改一下：$dp_{i,j}$ 表示以 $i$ 为起点，走 $2^j$ 步的偏移量，即走了多少格。转移方程就是：```dp[i][j]=(dp[i][j-1]+dp[ModN(i+dp[i][j-1])][j-1])%Mod;```。这样不会错误，且后面的查询不会复杂多少。  

这道题初始化也是一个难点。需要分类讨论。



我们定义 $las_i$ 表示第 $i$ 个位置及以前距离 $i$ 最近的 1 的位置，特别地，第 0 个位置为 1，那么就有：```las[i]=(a[i]==1?i:las[i-1]);```。这里需要断环成链，因为我们发现后面的循环都和区间 $[n+1,2n]$ 一样，所以对于 $las$ ，我们对 $[1,2n]$ 进行初始化。

#### 1. 当 $i+m$ 大于一个周期，即 $m \ge n$ 时

如果在一个周期内有至少一个 1，即 $las_n$ 大于 0 时：我们将 $n+(i+m) \bmod n$ 作为周期的余数。为什么要加 $n$？因为后面的循环是等价于 $[n+1,2n]$ 的而非 $[1,n]$。用 $m$ 减去这个余数得到几个整区间，再把其在 $[1,2n]$ 区间内对应的 $las$ 值加上，就是终点。

否则：无论如何都没有 1 给起点跳，就直接往后跳一格即可。  

那么就有```dp[i][0]=(las[n]?m-n-ModN(i+m)+las[n+ModN(i+m)]:1)```。

#### 2. 当 $i+m$ 小于等于一个周期，即 $m \lt n$ 时

这个情况比较常规。如果 $i+m$ 的及以前的 1 出现在起点 $i$ 之后，那么就是可以跳的，否则只能跳一格。  

那么就有```dp[i][0]=(las[i+m]>i?las[i+m]-i:1)```。  



然而，全局需要有两个模数：$n$ 和 $10^9+7$，如果只用一个数组会非常混乱（*~~其实似乎也可以~~*），所以我们搞两个数组，一个是模 $n$ 意义下的，一个是模 $10^9+7$ 意义下的。  

这里有一个小小的坑点，也可能是个人 rp 太低，当评测机波动的时候，```if(k)```和```if(k!=0)```相比```if(k>0)```要超时，ai 说的是因为前者有一个隐式转换，当数据规模大的时候可能会出现这样的情况，况且如果是```unsigned long long```这种没有负数的东西容易出问题，所以咱能写后者就不写前者！！！

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
#define rint register int 
inline int read(){
	int s=0,st=1;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (st=-1);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<1)+(s<<3)+(c^48);
		c=getchar();
	}
	return (st==-1?-s:s);
}
inline void write(int x){
	if(x<0){
		x=-x;
		putchar('-');
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
/*
las[i]: 第i个位置及以前最近的1的编号 
dp[i][j]: 以i为起点往后走2^j步到的偏移量 
*/
const int N=2e5+10,LogN=61,Mod=1e9+7;//
char GetC;
int n,m,q,s,k,cur,pos;
int las[2*N],a[2*N],dp_n[N][LogN+5],dp_mod[N][LogN+5];
inline int ModN(int x){
	return (x-1)%n+1;
}
signed main(){
	n=read(),m=read(),q=read();
	GetC=getchar();
	while(GetC<'0' || GetC>'9'){
		GetC=getchar();
	}
	for(rint i=1;i<=n;++i){
		a[i]=a[i+n]=GetC-48;
		GetC=getchar();
	}
	for(rint i=1;i<=2*n;++i){
		las[i]=(a[i]==1?i:las[i-1]);
	}
	for(rint i=1;i<=n;++i){
		if(m>=n){
			dp_n[i][0]=ModN(las[n]?(m-n-ModN(i+m)+las[n+ModN(i+m)]):1);//
			dp_mod[i][0]=(las[n]?(m-n-ModN(i+m)+las[n+ModN(i+m)]):1)%Mod;
			//cout<<"i: "<<i<<"; las: "<<las[ModN(i+m)]<<"; dp: "<<dp[i][0]<<"; zz: "<<(m-ModN(i+m)+las[ModN(i+m)])%Mod<<endl;
		}
		else{
			dp_n[i][0]=ModN(las[i+m]>i?las[i+m]-i:1);
			dp_mod[i][0]=(las[i+m]>i?las[i+m]-i:1)%Mod;
		}
	}
	
	for(rint j=1;j<=LogN;++j){
		for(rint i=1;i<=n;++i){
			//cout<<i<<' '<<j<<' '<<dp[3][0]<<endl;
			dp_n[i][j]=ModN(dp_n[i][j-1]+dp_n[ModN(i+dp_n[i][j-1])][j-1]);//
			dp_mod[i][j]=(dp_mod[i][j-1]+dp_mod[ModN(i+dp_n[i][j-1])][j-1])%Mod;
		}
	}
	//cout<<123123<<' '<<dp[3][0]<<endl;
	while(q--){
		s=read(),k=read();
		cur=s;
		pos=ModN(s);
		for(rint i=LogN;i>=0;--i){//k>0
			if((1ll<<i)<=k){
				//cout<<"s: "<<s<<"; i: "<<i<<"; dp: "<<dp[ModN(s)][i]<<"\n";
				cur=(cur+dp_mod[pos][i])%Mod;//
				pos=ModN(pos+dp_n[pos][i]);
				k-=(1ll<<i);
				//
			}
		}
		write(cur%Mod);
		putchar('\n');
	}
	return 0;
}
/*
3 9999 2
000
1 2
4 3
*/
/*
3 9999 2
001
1 2
4 3
*/
```
### [CF1473E Minimum Path](https://www.luogu.com.cn/problem/CF1473E)

当例题做的吃的比较透的分层图问题。  

先观察原式，我们可以发现原式等价于任意一条路径加二倍最小权值减最大权值，即 $\sum _{i \in E} - \max_{i \in E}w_i + 2 \times \min_{i \in E}w_i$，这看上去是个废话，实则把式子分成独立的三部分：最短路、最大权值的一条边、最小权值的一条边，这里就可以用分层图了。引用题解大佬的话来说，就是：

> 给定两次机会，一次要选出一条边的权值加上，还一次要选出一条边的权值减去，要最后结果最小。这种改变机会次数有限，且对应不同的权值，求最优方案的问题，应该想到：用分层图！

其实到这里就可以直接做了。这个式子可以分为先加后减、先减后加、单边特殊情况这三种建边方式，再跑最短路。我在代码注释里写得比较详细，可以自行查看。

接下来回答几个问题。



#### Q1：怎么保证答案符合题目的式子？

dijkstra 跑出来的最短路一定是题目让求的最小值，且减一个最大的加一个最小恰好满足**求最小**的贪心策略。换句话说，dijkstra 自动保证答案的正确性。

#### Q2：为什么要对 $dis_{i+3 \times n}$ 和 $dis_i$ 取 $\min$？

当且仅当所有边权都相等，即 $w _{i_{\max}} = w_{i_{\min}}$，此时 $w - w_{i_{\max}} + w_{i_{\min}} = w$，而 $dis_{i+3 \times n}$ 会错误地算成 $w - w_{i_{\max}} + 2  \times w_{i_{\min}} = 2 \times w$，而 $dis_i$ 正确且合法，所以在这种情况下会取 $dis_i$ 更优。  

我们还是简单证明一下其它情况下不合法的 $dis_i$ 不比 $dis_{i+3 \times n}$ 更优。

1. 定义：

    - 设路径 $P$ 的边权为 $w_1, w_2, \dots , w_k$。

    - $ans(P) = sum(P) - \max + \min$（题目要求值）。

    - $dis_i = sum(P)$（原始最短路）。

    - $dis_{i+ 3 \times n}=sum(P)- a + b$（分层图计算的答案，$a$、$b$ 为某两条边的权值）。

2. 若 $dis_i \lt dis_{i+3 \times n}$：
   - 即 $sum(P)<sum(P) - \max + \min$，得 $a \lt b$。
   - 由于 $a$ 为减去的边权，$b$ 为加上的边权，且 $\max \ge \min$：
     - 当 $a= \max$ 且 $b= \min$ 时，$ans(P)=sum(P)-a+b=dis_{i+3 \times n}$。
     - 当 $a \lt b$ 时，则 $sum(P)-a+b \gt sum(P)$，此时 $ans(P) \le sum(P)$。
3. 结论：当且仅当 $ans(P)=sum(P)$（即 $ \max = \min$ ）时，$dis_i$ 更优。



还是有些迷惑，因为分层图不能显式维护 $\max$ 和 $\min$，感觉分层图还是有问题……具体问题在哪里我也没懂，就介样吧。题解里有用 dp 的，[戳这里跳转](https://www.luogu.com.cn/article/bdechio7)。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
#define rint register int
#define PII pair<int,int>  
inline int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (f=-f);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<3)+(s<<1)+(c^48);
		c=getchar();
	}
	return (f==-1?-s:s);
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
const int N=2e5;
struct node{
	int v,w;
	node(int x,int y): v(x),w(y){}
};
int n,m,tu,tv,tw;
int dis[N*4+10];
bool vis[N*4+10];
vector<node> e[4*N+10];
priority_queue<PII,vector<PII>,greater<PII> > q;
inline void dijkstra(int ss){
	memset(dis,0x3f,sizeof(dis));
	memset(vis,0,sizeof(vis));
	q.push(make_pair(dis[ss]=0,ss));
	while(!q.empty()){
		PII t=q.top();
		q.pop();
		if(vis[t.second]) continue;
		vis[t.second]=1;
		for(auto i:e[t.second]){
			if(t.first+i.w<dis[i.v]){
				dis[i.v]=t.first+i.w;
				q.push(make_pair(dis[i.v],i.v));
			}
		}
	}
}
signed main(){
	n=read(),m=read();
	for(rint i=1;i<=m;++i){
		tu=read(),tv=read(),tw=read();
		//1
		e[tu].emplace_back(node(tv,tw));
		e[tv].emplace_back(node(tu,tw));
		//2
		e[tu+n].emplace_back(node(tv+n,tw));
		e[tv+n].emplace_back(node(tu+n,tw));
		//3
		e[tu+n*2].emplace_back(node(tv+n*2,tw));
		e[tv+n*2].emplace_back(node(tu+n*2,tw));
		//4
		e[tu+n*3].emplace_back(node(tv+n*3,tw));
		e[tv+n*3].emplace_back(node(tu+n*3,tw));
		//1 -> 2：减操作 
		e[tu].emplace_back(node(tv+n,0));
		e[tv].emplace_back(node(tu+n,0)); 
		//1 -> 3：加操作 
		e[tu].emplace_back(node(tv+n*2,2*tw));
		e[tv].emplace_back(node(tu+n*2,2*tw));
		//1 -> 4：单边特殊情况 
		e[tu].emplace_back(node(tv+n*3,tw));
		e[tv].emplace_back(node(tu+n*3,tw));
		//2 -> 4：先减后加
		e[tu+n].emplace_back(node(tv+n*3,2*tw));
		e[tv+n].emplace_back(node(tu+n*3,2*tw));
		//3 -> 4：先加后减
		e[tu+n*2].emplace_back(node(tv+n*3,0));
		e[tv+n*2].emplace_back(node(tu+n*3,0)); 
	}
	dijkstra(1);
	for(rint i=2;i<=n;++i){
		write(min(dis[i],dis[i+3*n]));
		putchar(' ');
	}
}
```
## 2025.4.4
### [P1108 低价购买](https://www.luogu.com.cn/problem/P1108)
这道题没有到蓝，我觉得。  

这道题有两问，第一问是裸的最长下降子序列，第二问是对于第一问的方案数。  

本身是很简单的，核心是```f[i]=max(f[i],f[j]+1)```和```cnt[i]+=cnt[j]```。但是，这样有可能会重复，因为每个价格会重复，那么下标不同的 LIS 值有可能是相同的。  

对于这样一个坑点，我们只需要进行去重操作，保留第一次计算方案即可，即：如果```f[i]==f[j] && a[i]==a[j]```（$j \lt i$）时，那么当前的 $cnt_i$ 值 $cnt_j$ 一定已经算过，将 $cnt_i$ 置为 $0$，而后面的 $j + 1, j+2, \dots$ 与 $j$ 无关，所以不影响答案。  
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long 
#define rint register int
#define PII pair<int,int>  
inline int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0' || c>'9'){
		(c=='-') && (f=-f);
		c=getchar();
	}
	while(c>='0' && c<='9'){
		s=(s<<3)+(s<<1)+(c^48);
		c=getchar();
	}
	return (f==-1?-s:s);
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9){
		write(x/10);
	}
	putchar(x%10+48);
}
const int N=5000;
int n,ans,num;
int a[N+5],f[N+5],cnt[N+5];

signed main(){
	n=read();
	for(rint i=1;i<=n;++i){
		a[i]=read();
	}
	f[1]=cnt[1]=1;
	for(rint i=1;i<=n;++i){
		f[i]=1;
		for(rint j=1;j<i;++j){
			if(a[i]<a[j]){
				f[i]=max(f[i],f[j]+1);
			}
		}
		if(f[i]==1) cnt[i]=1;
		ans=max(ans,f[i]);
	}
	write(ans);
	putchar(' ');
	for(rint i=1;i<=n;++i){
		for(rint j=1;j<i;++j){
			if(a[i]<a[j] && f[i]==f[j]+1){
				//cout<<i<<": "<<j<<endl; 
				cnt[i]+=cnt[j];
			}
			else if(f[i]==f[j] && a[i]==a[j]){//去重：当后面的值与前面的值相等时，后面一定包含前面的方案 
				cnt[i]=0; 
			}
		}
		if(ans==f[i]){
			num+=cnt[i];
		}
	}
	write(num);
	return 0;
} 
```
## 2025.7.6
### [P7913 [CSP-S 2021] 廊桥分配](https://www.luogu.com.cn/problem/P7913)
战线拉得很长的一道绿题，自己做的死活不对，看了好几遍题解，感觉好难qaq  

由于**先到先得**原则，又要使尽量少的廊桥拿到更多的飞机（虽然要求的是两个机场的廊桥加起来为 $n$，但显而易见的是，廊桥越多飞机越多），我们应当是尽量让飞机停靠在更小的编号上。这里的区间问题分支成了两个不同的解法，一个是[用两个优先队列维护最小廊桥编号和题目要求的右端点](https://www.luogu.com.cn/article/h8r7mrvj)，另一个是[用类似扫描线思想，二分实现，线段树或分块或树状数组进行区间操作](https://www.luogu.com.cn/article/kuw1x4d6)。这里讲第一个做法。

其实难点就在怎么找满足条件的最小廊桥。用一个优先队列或 multiset 会设计到遍历，超时。其实可以把一个拆成两个，一个找最小值，另一个来搞其它限制或辅助存储信息。一个依旧来存还没飞走的飞机的时间右端点和所在廊桥编号，新增一个来存空闲的廊桥。直接把时间右端点 r 小于等于当前左端点 l 的飞机全部飞走，存进第二个优先队列，而非又把它们存回去等到下次再来判断。这个做法让我想到了贪吃蛇那道题，可惜没写题解。

剩下的差不多了，就统计两个机场每种廊桥数量的最大飞机数，再相加即可。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 1e5;
struct node{
	int l, r;
	node(): l(0), r(0){}
	node(int i, int j): l(i), r(j){}
}a[N + 5], b[N + 5];
bool cmp(node i, node j){
	if(i.l == j.l) return i.r < j.r;
	return i.l < j.l;
}
struct CMP{
	bool operator()(const node i, const node j){
		if(i.r == j.r) return i.l > j.l;
		return i.r > j.r;
	}
};
priority_queue<node, vector<node>, CMP> q;//未离开的飞机 l: 廊桥编号 r: 结束时间（从小到大）
priority_queue<int, vector<int>, greater<int> > br;//空闲的廊桥，来维护廊桥编号最小值 
vector<node> tmp;
int s1[N + 5], s2[N + 5];
int main(){
	int n, m1, m2, cnt1 = 0, ans = 0;
	cin >> n >> m1 >>m2;
	
	for(int i = 1; i <= m1; ++i){
		cin >> a[i].l >> a[i].r;
	}
	sort(a + 1, a + 1 + m1, cmp);
	for(int i = 1; i <= n; ++i){
		br.push(i);
	}
	for(int i = 1; i <= m1; ++i){
		while(!q.empty() && q.top().r <= a[i].l){
			br.push(q.top().l);
			q.pop();
		}
		if(br.empty()) continue;
		q.push(node(br.top(), a[i].r));
		++s1[br.top()];
		br.pop();
	} 
	
	for(int i = 1; i <= m2; ++i){
		cin >> b[i].l >> b[i].r;
	}
	sort(b + 1, b + 1 + m2, cmp);
	priority_queue<node, vector<node>, CMP>().swap(q);
	priority_queue<int, vector<int>, greater<int> >().swap(br);
	for(int i = 1; i <= n; ++i){
		br.push(i);
	}
	for(int i = 1; i <= m2; ++i){
		while(!q.empty() && q.top().r <= b[i].l){
			br.push(q.top().l);
			q.pop();
		}
		if(br.empty()) continue;
		q.push(node(br.top(), b[i].r));
		++s2[br.top()];
		br.pop();
	} 
	
	for(int i = 1; i <= n; ++i){
		s1[i] += s1[i - 1];
		s2[i] += s2[i - 1];
	}
	for(int i = 0; i <= n; ++i){
		ans = max(ans, s1[i] + s2[n - i]);
	}
	cout << ans;
	return 0;
}
```
## 2025.7.7
### [P11844 [USACO25FEB] Friendship Editing G](https://www.luogu.com.cn/problem/P11844)
[写了题解](https://www.luogu.com.cn/article/rgpy0ntt)，但其实仍然很迷惑为什么会想到，然后其他题解还有正着想的，更难想到，绞尽脑汁不知道该怎么想到这些性质qaq……
#### 题意
给定一个简单无向图，进行一些操作，每一次操作增加或减少一条边，使得图中任意一条边，存在一个端点与除该边之外的每一个点有边相连，输出操作数的最小值。  

#### 思路
题目给定的图的性质和完全图（任意两点都有边相连）很像，但不完全一样。考虑其补图是不是完全图，我们发现若其补图存在一条边 $(u,v)$ 使得其中有端点 $v$ 不与点 $c$ 相连（两个端点都不相连是一样的），那么补图的补图即原图就有边 $(u, c)$ 但 $u$ 和 $c$ 都不与 $v$ 相连，与题目要求性质相悖，所以一定补图一定有 $(u, v)$、$(u,c)$、$(v,c)$ 的边，即补图是一个完全图。

问题转化成了怎么增删边使得补图是一个完全图。定义 $f_i$ 表示点集为 $i$ 的满足条件的最小操作数，作为状压 dp 的转移方程应为 $f_S = \min(f_S, f_T + calc(S - T))$，其中 $S - T$ 表示差集运算，即包含于 $S$ 但不包含于 $T$ 的部分，计算函数 $calc$ 表示使得当前点集变成完全图的操作数。  

对于 $calc$ 的运算，我们可以用数组 $s$ 预处理，十分暴力地枚举每一个点集中每两个点需不需要操作即可，如果点 $j$ 在点集里，但同在点集里的点 $k$ 与 $j$ 没有边相连，那么就加边；如果点 $j$ 在点集里，但不在点集里的点 $k$ 却与 $j$ 相连了，那么就删边。把这两种情况的操作数加上就行。

在计算 $s$ 时，因为无向图，如果双层循环都从 $1$ 到 $n$ 遍历会导致重复，你可以选择改变循环端点值使得不重复（代码所示），也可以选择在最后除以二。

时间复杂度 $\mathcal{O}(n^2 2^n + 3^n)$。
#### 代码
这里用了快读，略显冗长。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
inline int read(){
	int s = 0, st = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		(c == '-') && (st = -1);
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		s = (s << 1) + (s << 3) + (c ^ 48);
		c = getchar();
	}
	return s * st;
}
inline void write(int x){
	if(x < 0){
		 x = -x;
		 putchar('-');
	}
	if(x > 9) write(x / 10);
	putchar(x % 10 + 48);
}
const int N = 16, M = 120;
bool e[M + 5][M + 5];
int f[(1 << N) + 5], s[(1 << N) + 5];
/*
s[i]: 点集为i变成团的增加边数
f[i]: 点集为i满足条件的操作次数 
*/
signed main(){
	int n = read(), m = read(), S;
	S = (1 << n) - 1;
	memset(e, 1, sizeof(e));
	for(int i = 1; i <= m; ++i){
		int u = read(), v = read();
		e[u][v] = e[v][u] = 0;
	}
	for(int i = 1; i <= S; ++i){
		for(int j = 1; j <= n; ++j){
			if(((1 << j - 1) & i) == 0) continue;
			for(int k = j + 1; k <= n; ++k){
				if(j == k) continue;
				if(((1 << k - 1) & i) == 0) s[i] += e[j][k];//有边删 
				else s[i] += !e[j][k];//没边添 
			}
		}
	}
	
	for(int i = 0; i <= S; ++i){
		f[i] = s[i];
		for(int j = i; j > 0; j = (j - 1) & i){
			f[i] = min(f[i], f[i ^ j] + s[j]);
		}
	}
	write(f[S]);
	return 0;
}

```
## 2025.7.8
### [CF855E Salazar Slytherin's Locket](https://www.luogu.com.cn/problem/CF855E)
时隔五个月，终于又开始了**数位dp**，可惜当年一遍过的时代早已过去，现在要调114514小时，甚至对照题解都找不出错误来……话说我到底什么时候橙名啊，，提交了才能看讨论区，CF 又不能提交，烦死了。

这道题比较板，当时还自己想出来异或来着，好激动的，结果想错了，应该状压。

这道题错点和关键点在于，要全局记忆化否则会超时，需要多加一维记录“进制”，然后在代码中的最大数限制特判“top”不能记录，因为每次搜索的 top 仅对当前数有用，换一个数就不是那个“top”了。

还是小草帮我调出来的（乐。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int b, l, r, nums;
int num[65], dp[15][65][2][1050];
int dfs(int step, bool top, bool _0, int even){
	if(!top && dp[b][step][_0][even] != -1) return dp[b][step][_0][even];
	if(step == 0){
		return even == 0 && !_0;
	}
	int up = (top ? num[step] : b - 1), cnt = 0;
	for(int i = 0; i <= up; ++i){
		cnt += dfs(step - 1, top && (i == up), _0 && (i == 0), ((_0 && (i == 0)) ? 0 : even ^ (1 << i)));
	}
	if(!top) dp[b][step][_0][even] = cnt;//这个限制仅针对当前数而非所有数 
	return cnt;
}
inline int get(int x){
	nums = 0;
	while(x > 0){
		num[++nums] = x % b;
		x /= b;
	}
	return dfs(nums, 1, 1, 0);
}
inline void run(){
	cin >> b >> l >> r;
	cout << get(r) - get(l - 1) << '\n';
}
signed main(){
	memset(dp, -1, sizeof(dp));
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	int q;
	cin >> q;
	while(q--) run();
	return 0;
}
```
## 2025.8.19
又是好久没有写这个了呢，确实写起来比较费时间，但不写估计没过多久就会忘记……
### [AT_abc397_d](https://atcoder.jp/contests/abc397/tasks/abc397_d)
一道数学题，求 $x ^ 3 - y ^3 = N$ 的一对正整数解，什么时候推广到指数为 $p$ 呢？

我们应当因式分解，或用一个字母表示出两个字母，或者表示成加法（因为减法无法确定单调性）。观察到两个字母指数相同，可以另 $x = y + d$，得到 $(y + d) ^ 3 - y ^ 3 = y ^ 3 + 3y ^ 2d + 3yd ^ 2 + d ^ 3 - y ^ 3 = d(3y ^ 2 + 3dy + d ^ 2) = N$，消掉了两个三次项。现在就只剩下几个正整数相加了，已经可以通过枚举做高次数为 $3$ 次的 $d$，$\log_3N$ 地得到答案。现在我们尝试用 $d$ 表示 $y$。

怎么方便怎么来，令 $p = y^2 + dy$，得 $y = \frac{-d + \sqrt{d^2 + 4p}}{2}$，且 $p = \frac{\frac{N}{d} - d ^ 2}{3}$。到这里已经做出来了，只需枚举 $d$，先看 $N$ 是否是 $d$ 的倍数（由第一个式子），再算出对应 $x$、$y$，看看是否满足“正整数”要求和 $x ^ 3 - y ^ 3 = N$ 即可。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
signed main(){
	long long n;
	scanf("%lld", &n);
	for(int d = 1; d * d * d <= n; ++d){
		if(n % d != 0) continue;
		int p = (n / d - d * d);
		if(p % 3 != 0) continue;
		p /= 3;
		int y = (-d + 1.0 * sqrt(d * d + 4 * p)) / 2;
		int x = y + d;
		if(x > 0 && y > 0 && x * x * x - y * y * y == n){
			printf("%lld %lld", x, y);
			return 0;
		}
	}
	printf("-1");
	return 0;
} 
```
## 2025.8.21
### [B 【0820 初2023A】逛餐馆](https://junior.local.cwoi.com.cn:8443/contest/C0380/problem/B)
一套S-的考试题，只做了110分，而zcy他们做了300多分，实力悬殊啊……

对于这道题，每个餐馆的价值是一样的，都是 1，而且我们一定只往前走不回头，所以我们可以线性枚举餐馆，然后走一步看一步，如果时间超过限制，就把时间最大的几个删掉（不吃），最后更新答案即可。

可恶，这道简单贪心没想到，dp 优化不来，最后用线段树蒙贪心策略，有一个变量还写错导致 RE 了，我哭……

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
inline int read(){
	int s = 0, st = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		(c == '-') && (st = -1);
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		s = (s << 3) + (s << 1) + (c ^ 48);
		c = getchar();
	}
	return s * st;
}
inline void write(int x){
	if(x < 0){
		putchar('-');
		x = -x;
	} 
	if(x > 9) write(x / 10);
	putchar(x % 10 + 48);
}
const int N = 1e5, M = 1e4;
struct node{
	int dis, tim;
}a[N + 5];
bool cmp(node i, node j){
	return i.dis < j.dis;
}
signed main(){
	int n = read(), m = read(), ans = 0, sum = 0, sz = 0;
	for(int i = 1; i <= n; ++i){
		a[i].dis = read(), a[i].tim = read();
	} 
	sort(a + 1, a + 1 + n, cmp);
	priority_queue<int> q;
	for(int i = 1; i <= n; ++i){
		q.push(a[i].tim);
		sum += a[i].tim;
		++sz;
		while(!q.empty() && sum > m - a[i].dis){
			sum -= q.top();
			q.pop();
			--sz;
		}
		ans = max(ans, sz);
	}
	write(ans);
	return 0;
}
```
### [C 【0820 初2023A】符文师](https://junior.local.cwoi.com.cn:8443/contest/C0380/problem/C)
背包 dp 题，是的居然就是 01 背包的模板题。

因为有第一种操作，我们可以把它看成一种环上的操作。首先对于答案集合 $S$ 有 $\sum L[i] \le n$，否则答案集合一定会存在相互覆盖被删的情况。然后题目就变成了 $\sum L[i] \le n$、求 $\sum D[i]$ 最大，01 背包板子。

最棘手的地方是正确性，跑完之后的答案，会不会存在 $S$ 中相互覆盖的情况？当 $\sum L[i] \le n$、环上相邻答案卡牌的距离和 $\sum s[i] = n$，一定存在 $i$ 使得 $L[i] \le s[i]$，那么删掉这张牌不会影响答案集合，以此类推。

以上就是结论 $\sum L[i] \le n$ 是答案集合合法的充要条件，证明充分性、必要性的过程。事实上是可以感性理解的。

所以有时候从题意思考不出来，可以从答案的性质入手，和[CF1659E AND-MEX Walk](https://www.luogu.com.cn/problem/CF1659E)一样。
```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int s = 0, st = 1;
	char c = getchar();
	while(c < '0' || c > '9'){
		(c == '-') && (st = -1);
		c = getchar();
	}
	while(c >= '0' && c <= '9'){
		s = (s << 3) + (s << 1) + (c ^ 48);
		c = getchar();
	}
	return s * st;
}
inline void write(int x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9) write(x / 10);
	putchar(x % 10 + 48);
}
const int N = 1e3;
int v[N + 5], w[N + 5], f[N * N + 5];
int main(){
	int n = read();
	for(int i = 1; i <= n; ++i){
		v[i] = read();
	}
	for(int i = 1; i <= n; ++i){
		w[i] = read();
	}
	for(int i = 1; i <= n; ++i){
		for(int j = n; j >= v[i]; --j){
			f[j] = max(f[j], f[j - v[i]] + w[i]);
		}
	}
	write(f[n]);
	return 0;
}

```
### [AT_abc400_f [ABC400F] Happy Birthday! 3](https://www.luogu.com.cn/problem/AT_abc400_f)
区间 dp，但非模板。

先断环成链。

设 $f_{i, j}$ 表示区间 $[i, j]$ 染成目标颜色的最小代价，我们通过右端点 $j$ 的染色来转移。有两种转移方式：  
1. 直接对 $j$ 染色，此时 $f_{i, j} \gets f_{i, j - 1} + f_{j, j}$。
2. 通过和 $j$ 目标色一样的点 $k$，先把区间$[k, j]$ 染成目标色，然后再对区间 $[k + 1, j - 1]$ 染色。因为我们已经把 $k$ 染过了，所以只需要扩展长度 $j - k$ 即可，最后 $f_{i, j} \gets f_{i, k} + j - k + f_{k + 1, j -1}$。这里有一个小细节，如果 $k = j - 1$，那么两个 $k$ 和 $j$ 之间没有区间，所以 $f_{k + 1, j - 1}$ 应该设为 $0$，因此初始化时我们不应该把 $f$ 赋为极大值。

在以上两者取最小值即可。最后答案是每一个长度为 $n$ 的区间。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define LL long long
const int N = 800;
int c[N + 5];
LL x[N + 5], f[N + 5][N + 5];
int main(){
	int n;
	LL ans = 1e12;
	cin >> n;
	for(int i = 1; i <= n; ++i){
		cin >> c[i];
		c[i + n] = c[i];
	}
	for(int i = 1; i <= n; ++i){
		cin >> x[i];
	}
//	for(int i = 1; i <= n * 2; ++i){
//		for(int j = 1; j <= n * 2; ++j){
//			if(i == j) f[i][i] = x[c[i]] + 1;
//			else f[i][j] = 1e12;
//		}
//	}
	for(int i = 1; i <= n * 2; ++i){
		f[i][i] = 1 + x[c[i]];
	}
	for(int len = 2; len <= 2 * n; ++len){
		for(int i = 1; i + len - 1 <= 2 * n; ++i){
			int j = i + len - 1;
			f[i][j] = f[i][j - 1] + f[j][j];
			for(int k = i; k < j; ++k){
				if(c[k] == c[j]){ //当两端相等，先翻后里 
					f[i][j] = min(f[i][j], f[i][k] + j - k + f[k + 1][j - 1]);
				}
			}
		}
	}
	for(int i = 1; i <= n; ++i) ans = min(ans, f[i][i + n - 1]);
	cout << ans;
	return 0;
}
```
### [AT_abc400_c [ABC400C] 2^a b^2](https://www.luogu.com.cn/problem/AT_abc400_c)
令 $a = 2k+1(k \ge 0)$，则有 $2 ^ {2k + 1} \times b ^ 2 = 2 \times 2 ^ {2k} \times b ^ 2 = 2 \times (2 ^ k \times b) ^ 2$，即正整数的平方的两倍。

令 $a = 2k(k \gt 0)$，则有 $2 ^ {2k} \times b ^ 2 = (2 ^ k \times b )^ 2$，即正偶数的平方。

所以最后的答案为 $\sqrt{\lfloor \frac{n}{2}}\rfloor + \lfloor \frac{\sqrt{n}}{2} \rfloor$，注意都是下取整。

所以跟幂有关的题，可以讨论参数的奇偶性，因为好分。
```cpp
#include<bits/stdc++.h>
using namespace std;

int main(){
	long long n, ans, ans1, ans2;
	cin >> n;
	ans1 = sqrtl(n) / 2, ans2 = sqrtl(n / 2);
	ans =  ans1 + ans2;
	cout << ans;
	return 0;
}

```
什么，为什么代码和描述都跟第一篇题解那么像？我是不会承认我连这道黄题都不会做的（bushi
## 2025.8.28
### [AT_abc406_e [ABC406E] Popcount Sum 3](https://www.luogu.com.cn/problem/AT_abc406_e)
qaq，数位dp板子都不会做了……

首先不要把求和看成求个数，其次我们还是要求个数，但是顺便把和求了。可以把个数、和打包成pair，每一位对和的贡献是：这一位以后的数的个数乘这一位本来应该是多少。

描述太抽象，代码就是：```sum = (sum + cur.first * ((i << step - 1) % Mod) % Mod + cur.second) % Mod;```，因为这一位会和这一位以下的所有数组合成新数，所以就要在原本的 ```i << step - 1``` 的基础上乘上 ```cur.first```，最后再加上这位以下的不需要这位的和即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define PII pair<int, int>  
const int Mod = 998244353;
int nums, n, k;
int num[65], dp[65][2][65], g[65][2][65];
PII dfs(int step, bool top, int _1){
	if(dp[step][top][_1] != -1) return make_pair(dp[step][top][_1], g[step][top][_1]);
	if(step < 1){
		if(_1 == k) return {1, 0};
		else return {0, 0};
	}
	int lim = top ? num[step] : 1, cnt = 0, sum = 0;
	for(int i = 0; i <= lim; ++i){
		PII cur = dfs(step - 1, top & i == lim, _1 + i);
		cnt = (cnt + cur.first) % Mod;
		sum = (sum + cur.first * ((i << step - 1) % Mod) % Mod + cur.second) % Mod;
	}
	return {dp[step][top][_1] = cnt, g[step][top][_1] = sum};
}
inline void run(){
	cin >> n >> k;
	nums = 0;
	while(n){
		num[++nums] = n & 1;
		n >>= 1;
	}
	memset(dp, -1, sizeof(dp));
	memset(g, 0, sizeof(g));
	cout << dfs(nums, 1, 0).second << '\n';
}
signed main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	int T;
	cin >> T;
	while(T--) run();
	return 0;
}
```
### [AT_abc408_d [ABC408D] Flip to Gather](https://www.luogu.com.cn/problem/AT_abc408_d)
现在是黄题重灾区。

相当于要找一个区间 $[l, r]$，使得 $[l, r]$ 内的 0 变成 1，剩下的都变成 0。所以我们要用总的 1 的个数减去 $[l, r]$ 1 的个数加上 $[l,r]$ 0 的个数。括号括一下，就是总的 1 的个数减去 $[l, r]$ 1 的个数减去负的 $[l,r]$ 中 0 的个数。使得减数最大，可以用基础 dp 的最大子段和求解。

观察。注意。启示。
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5;
int a[N + 5];
inline void run(){
	int n, _1 = 0, sum = 0, ans = 0;
	cin >> n;
	for(int i = 1; i <= n; ++i){
		char x;
		cin >> x;
		a[i] = x - '0';
		_1 += a[i];
		if(a[i] == 0) a[i] = -1;
	}
	for(int i = 1; i <= n; ++i){
		sum = max(0, sum + a[i]);
		ans = max(ans, sum);
	}
	cout << _1 - ans << '\n';
}
int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	int T;
	cin >> T;
	while(T--) run();
	return 0;
}
```