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