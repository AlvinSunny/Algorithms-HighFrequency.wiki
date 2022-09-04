[剑指 Offer 62. 圆圈中最后剩下的数字](https://leetcode.cn/problems/yuan-quan-zhong-zui-hou-sheng-xia-de-shu-zi-lcof/)

0,1,···,n-1这n个数字排成一个圆圈，从数字0开始，每次从这个圆圈里删除第m个数字（删除后从下一个数字开始计数）。求出这个圆圈里剩下的最后一个数字。

例如，0、1、2、3、4这5个数字组成一个圆圈，从数字0开始每次删除第3个数字，则删除的前4个数字依次是2、0、4、1，因此最后剩下的数字是3。

示例 1：
输入: n = 5, m = 3
输出: 3

示例 2：
输入: n = 10, m = 17
输出: 2
 
限制：
1 <= n <= 10^5
1 <= m <= 10^6

思路：这其实就是著名的约瑟夫环问题,有n个人，每当报数到第m个人时，就杀掉他，求最后胜利者编号
计算公式： f(n,m) = (f(n-1,m)+m)%n  , n是数据规模是变化的 最后的%n是为了防止索引越界； 举例：f(11,3) = f(10,3) + 3 


```

class Solution {

    //递归 O(n) O(n)
    public int lastRemaining1(int n, int m) {
        //只有一个人，那么编号就是0
        if(n == 1) return 0;
        //约瑟夫环公式：f(n,m) = (f(n-1,m)+m)%n ,%n是为了防止索引越界
        return (lastRemaining(n-1,m) + m)%n;
    }

    //迭代 O(n) O(1)
    public int lastRemaining(int n, int m) {
        if(n < 1) return 0;
        //约瑟夫环公式：f(n,m) = (f(n-1,m)+m)%n ,%n是为了防止索引越界
        int result = 0;
        for(int i = 2;i <= n;i++) {
            result = (result + m)%i;
        }
        return result;
    }

    /**
     递推过程：
     f(1,3) = 0;
     ...
     f(7,3) = (f(6,3)+3)%7;
     f(8,3) = (f(7,3)+3)%8;
     f(9,3) = (f(8,3)+3)%9;
     f(10,3) = (f(9,3)+3)%10;

     结论：f(n,m) = (f(n-1,m)+m)%n
     
     */

}

```