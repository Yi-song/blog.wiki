
# 1、两个栈实现队列
题目：利用栈的push()与pop()实现队列的add()与remove()
``` java
public class CQueue {
    private Stack<Integer> a;
    private Stack<Integer> b;

    public CQueue(){
        a = new Stack<>();
        b = new Stack<>();
    }
    public void appendTail(Integer value) {
        a.push(value);
    }

    public Integer deleteHead() {
        if (!b.empty()){
            return b.pop();
        }
        if (a.empty()){
            return -1;
        }
        while (!a.empty()){
            b.push(a.pop());
        }
        return b.pop();
    }
}
```
注：java中的Stack与LinkedList都可以表示栈，但是经过测试发现，将上面的Stack更换为LinkedList后，执行时间由58ms变为了35 ms。原因： LinkedList底层使用的数据结构是链表、Stack底层结构使用的数据结构是数组，在增、删方面，链表性能优于数组，在查询方面，数组性能优于链表，由于上面的代码使用的是增删功能，所以LinkedList的性能优于Stack。

# 2、反转链表
``` java
    ListNode pre = null;
    ListNode next = null;
   
    while(head!=null){

        next = head.next;
        head.next = pre;
        pre = head;
        head = next;
    }
    return pre;
}
```
思路：


# 3、二进制中1的个数
题目：请实现一个函数，输入一个整数，输出该数二进制表示中1的个数。例如把9表示成二进制是1001，有2位是1。因此如果输入9，该函数输出2。
``` java
public static int NumberOf1Solution2(int n)
    {
        int count = 0;
        uint flag = 1;//uint表示flag无符号。
        while (flag >= 1)//当flag一直左移，移动32次之后，就会变成0.循环停止
        {
            if ((n & flag) > 0)
            {
                count++;
            }
            flag = flag << 1;
        }
        return count;
    }
```
思路：首先把i和1做与运算，判断i的最低位是不是为1。接着把1左移一位得到2，再和i做与运算就能判断i的次低位是不是1。这样反复左移，每次都能判断i的其中一位是不是1。# 

# 4、二维数组的查找
题目：在一个二维数组中（每个一维数组的长度相同），每一行都按照从左到右递增的顺序排序，每一列都按照从上到下递增的顺序排序。请完成一个函数，输入这样的一个二维数组和一个整数，判断数组中是否含有该整数。
``` java
//思路一：对每一行数组进行二分查找
public boolean Find(int [][] array,int target) {    
     for(int i=0;i<array.length;i++){
         int low=0;
         int high=array[i].length-1;
         while(low<=high){
             int mid=(low+high)/2;
             if(target>array[i][mid])
                 low=mid+1;
             else if(target<array[i][mid])
                 high=mid-1;
             else
                 return true;
         }
        }
     return false;
    }

//思路二：我们选取矩阵的右上角元素，当target元素比右上角元素小时，列向左移动一下
//（col--）当target元素比右上角元素大时，行向下移动一行（row++）
public boolean Find(int [][] array,int target) {
        int row=0; //第一行
        int col=array[0].length-1;//最后一列
        while(row<=array.length-1&&col>=0){
            if(target==array[row][col])
                return true;
            else if(target>array[row][col])
                row++;
            else
                col--;
        }
        return false;
    }
```
# 5、复杂链表的复制
请实现 copyRandomList 函数，复制一个复杂链表。在复杂链表中，每个节点除了有一个 next 指针指向下一个节点，还有一个 random 指针指向链表中的任意节点或者 null。
``` java
/*
// Definition for a Node.
class Node {
    int val;
    Node next;
    Node random;

    public Node(int val) {
        this.val = val;
        this.next = null;
        this.random = null;
    }
}
*/
class Solution {
    public Node copyRandomList(Node head) {
        if(head == null){
            return null;
        }
        Map<Node, Node> oldNew = new HashMap<>();
        Node cur = head;
        while(cur != null){
            oldNew.put(cur,new Node(cur.val));
            cur = cur.next;
        }
        cur = head;
        while(cur != null){
            Node curCopy = oldNew.get(cur);
            curCopy.next = oldNew.get(cur.next);
            curCopy.random = oldNew.get(cur.random);
            cur = cur.next;
        }
        return oldNew.get(head);
    }
}
```
思路
利用哈希表的查询特点，考虑构建 原链表节点 和 新链表对应节点 的键值对映射关系，再遍历构建新链表各节点的 next 和 random 引用指向即可。
# 6、数组中的重复数字
题目：在一个长度为 n 的数组 nums 里的所有数字都在 0～n-1 的范围内。数组中某些数字是重复的，但不知道有几个数字重复了，也不知道每个数字重复了几次。请找出数组中任意一个重复的数字
``` java
class Solution {
    public int findRepeatNumber(int[] nums) {
        int i = 0;
        while(i < nums.length) {
            if(nums[i] == i) {
                i++;
                continue;
            }
            if(nums[nums[i]] == nums[i]) return nums[i];
            int temp = nums[i];
            nums[i] = nums[temp];
            nums[temp] = temp;

        }
        return -1;
    }
}
```
思路：
利用额外的空间set结构，很容易做出来。此时的时间复杂度和空间复杂度都是O(n)。
利用一种互换逻辑，可以将空间复杂度将至O(1)。
题目中有关键点：“在一个长度为 n 的数组 nums 里的所有数字都在 0～n-1 的范围内”，这句话说明数组中的数值最大不会超过索引值，那我们可以试图将提供给我们的数组变成数组值与数组索引相同的数组。假设提供给我们的数组中不存在重复数字，那我们可以通过“循环遍历数据，先判断num[i]与i是否相同，相同的话继续进行循环，不同就将num[i]这个值放到索引为nums[i]处，将索引为nums[i]处的值放在索引为i处。（即进行num[i]与num[num[i]]的交换），然后判断放在索引为i处的值是否等于i，这个过程会不断的进行，交换之后就判断是不是相同，相同就继续循环，不同就再次进行交换，直到相同为止”的方式构建成组值与数组索引相同的数组，如果数组中不存在重复数据，利用上面的流程最终我们会构建出来数组值与数组索引相同的数组。那在交换两个位置值之前增加一个判断条件，判断要交换的两个位置的值是否一样;这样的话，如果存在重复的值，就一定能找出来。如下图所示：在第二次交换之前进行了一次比较发现相同，就返回了。
<img width="444" alt="WX20220313-112648@2x" src="https://user-images.githubusercontent.com/53039828/158043962-ab8d3290-bd69-4b99-9f25-841a9448a3a5.png">
# 7、 在排序数组中查找数字
题目:统计一个数字在排序数组中出现的次数
``` java

```
# 8、0～n-1 中缺失的数字
题目:一个长度为n-1的递增排序数组中的所有数字都是唯一的，并且每个数字都在范围0～n-1之内。在范围0～n-1内的n个数字中有且只有一个数字不在该数组中，请找出这个数字
``` java
class Solution {
    public int missingNumber(int[] nums) {
        int i = 0, j = nums.length - 1;
        while(i <= j) {
            int m = (i + j) / 2;
            if(nums[m] == m) i = m + 1;
            else j = m - 1;
        }
        return i;
    }
}

作者：jyd
链接：https://leetcode-cn.com/problems/que-shi-de-shu-zi-lcof/solution/mian-shi-ti-53-ii-0n-1zhong-que-shi-de-shu-zi-er-f/
来源：力扣（LeetCode）
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。
```
思路一：自己首先想到的是采用累加法计算0~n的和，在去减去数组中所有值，剩下的就是所求结果。时间复杂度o(n),空间复杂度o(1).
思路二：**排序数组中的搜索问题，首先想到 `二分法` 解决**
根据题意，数组可以按照以下规则划分为两部分。
左子数组： nums[i]  = i
右子数组： nums[i] != i 
缺失的数字等于 “右子数组的首位元素” 对应的索引；因此考虑使用二分法查找 “右子数组的首位元素”

<img width="489" alt="image" src="https://user-images.githubusercontent.com/53039828/160267350-a4d5e68d-a254-4beb-98df-96fe507fb781.png">
