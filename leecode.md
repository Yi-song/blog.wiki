
# 目录
* [算法概述](#算法概述)
* [递归](#递归)
* [数组专题](#数组专题)
* [排序专题](#排序专题)

# 算法概述

![算法概述](https://user-images.githubusercontent.com/53039828/163663764-01680e44-9d70-4dc0-986d-fde70ba31f2a.png)

# 递归

![递归](https://user-images.githubusercontent.com/53039828/163663824-f4f6bff1-b1cd-4fac-ba2c-473d193e1276.png)

## 1.1 爬楼梯
题目：假设你正在爬楼梯。需要 n 阶你才能到达楼顶。每次你可以爬 1 或 2 个台阶。你有多少种不同的方法可以爬到楼顶呢？
``` java
//思路一递归代码
class Solution {
    public int climbStairs(int n) {
        if(n == 1){
            return 1;
        }
        if(n == 2){
            return 2;
        }
        return climbStairs(n-1) + climbStairs(n-2);
    }
}

//思路二，基于递归，将已经计算过的函数，存入hashmap。
class Solution {

    public HashMap<Integer,Integer> map = new HashMap<>();

    public int climbStairs(int n) {
        //首先从map中取，有就返回
        if(map.get(n)!=null){
            return map.get(n);
        }
        if(n == 1){
            map.put(1,1);
            return 1;
        }
        if(n == 2){
            map.put(2,2);
            return 2;
        }
        //计算结果
        int result = climbStairs(n-1) + climbStairs(n-2);
        //结果存入map
        map.put(n,result);
        return result;
    }
}

//思路三，将递归改造为循环的方式，自下而上的计算最终结果。
class Solution {
    public int climbStairs(int n) {
        int[] nums = new int[n+1];
        
        nums[0] = 1;
        nums[1] = 1;
        for(int i = 2;i<nums.length;i++){
            nums[i] = nums[i-1]+nums[i-2];
        }
        return nums[n];
    }
}
```
思路一：
按照递归的思想：一个父问题可以拆成多个子问题且父子问题的解法相同，父问题是：n个台阶有多少种走法；假设我们第一步是爬1，那剩下的台阶的走法又回到了父问题；假设我们第一步是爬2，那剩下台阶的走法也又回到了父问题；爬1的总走法和爬2的总走法加起来就是父问题的总走法了。而子问题爬1和爬2有可以继续拆下去。当台阶拆到只剩两个时，就剩下两种走法，当台阶拆到只剩下1个时，就剩下一种走法。

思路二：
按照递归的思想去实现的代码放到leecode去执行会发现超时，这就是递归的弊端之一，存在重复计算的问题，以6个台阶为例，如下图：
<img width="417" alt="image" src="https://user-images.githubusercontent.com/53039828/163659652-5532ec12-d3cb-45d4-83de-c62059b175ee.png">

在你计算f(6)时，需要计算f(4)、f(5),计算f(5)时需要计算f(3)和f(4),图中标注颜色的部分就是重复计算的部分。我们可以针对存在重复计算的问题，采用空间换时间的策略，利用一下HashMap将已经计算过的存入，这样下次就不需要再次计算。

思路三：
我们根据思路二中的图片可以看到，递归的思路是从上到下不断拆分，我们换一种思路，由下而上，我们的最终目标是计算f(n),那我们就从最下面开始，先计算f(1)和f(2),得出f(3),再根据已经计算得到的f(2)与f(3)计算f(4),再根据计算得到的f(3)和f(4)计算f(5),这不就是著名的斐波那契数列吗？

# 数组专题

## 2.1 两数之和

题目：将一个数组中两个数相加得目标数的组合都找出来，返回下标。

``` java
//思路一：双重循环暴力求解
class Solution {
    public int[] twoSum(int[] nums, int target) {
        int[] result = new int[2];
        for(int i = 0; i<nums.length;i++){
            for(int j = i+1;j<nums.length;j++){
                if(nums[i] + nums[j] == target){
                    result[0] = i;
                    result[i] = j;
                    return result;
                }
            }
        }
    }
}
//思路二：
class Solution {
    public int[] twoSum(int[] nums, int target) {
        int[] result = new int[2];
        Map<Integer,Integer> map = new HashMap<>();
        for(int i = 0; i<nums.length;i++){
            int partOfTarget = target - nums[i];
            if(map.get(partOfTarget)!=null){
                result[0] = i;
                result[1] = map.get(partOfTarget);
                return result;
            }
            map.put(nums[i],i);
        }
        return result;
    }
}


```

思路一：双指针的暴力解法，循环内套循环，

思路二：我们来分析暴力解法，看一下是否有优化的地方，首先我们外层遍历的循环体中，每拿到一个数字，都要再遍历一次数组，内层遍历的目的就是拿到两个值相加为target。我们可以想办法将内层遍历的时间复杂度o(n)，降为o(1),老思路，空间换时间，我们增加一个HashMap，在遍历的过程中，将已经遍历过去的数值和其对应的下标存入map，这样，后面的遍历就可以直接从map中拿。

## 2.2 合并两个有序数组
题目：存在两个非递减顺序排列的整数数组 nums1 和 nums2，另有两个整数 m 和 n ，分别表示 nums1 和 nums2 中的元素数目。请你 合并 nums2 到 nums1 中，使合并后的数组同样按 非递减顺序 排列。
注意：最终，合并后数组不应由函数返回，而是存储在数组 nums1 中。为了应对这种情况，nums1 的初始长度为 m + n，其中前 m 个元素表示应合并的元素，后 n 个元素为 0 ，应忽略。nums2 的长度为 n 。
``` java
//思路一：利用jdk提供的Arrays.sort函数(快排算法)
class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        for (int i = 0; i < n; i++) {
            nums1[m+i] = nums2[i];
        }
        Arrays.sort(nums1);
    }
}
//思路二：双指针+正序
class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        int k = m+n;
        int[] temp = new int[k];
        int cursor1 = 0;
        int cursor2 = 0;
        for (int i = 0; i < k; i++) {
            if (cursor1>=m){//当指针1大于元素个数时，将另外一个数组的值依次放入临时数组
                temp[i] = nums2[cursor2++];
            }else if(cursor2>=n){//当指针2大于元素个数时，将另外一个数组的值依次放入临时数组
                temp[i] = nums1[cursor1++];
            }else if(nums1[cursor1] < nums2[cursor2]){
                temp[i] = nums1[cursor1++];
            }else {
                temp[i] = nums2[cursor2++];
            }
        }
        for (int j = 0; j < k; j++) {
            nums1[j] = temp[j];
        }
    }
}
//思路三：双指针+倒叙
class Solution {
   public void merge(int[] nums1, int m, int[] nums2, int n) {
        int k = m+n;
        int cursor1 = m-1;
        int cursor2 = n-1;
        for (int i = k-1; i >= 0; i--) {
            if (cursor1<0){
                nums1[i] = nums2[cursor2--];
            }else if(cursor2<0){
                nums1[i] = nums1[cursor1--];
            }else if(nums1[cursor1] > nums2[cursor2]){
                nums1[i] = nums1[cursor1--];
            }else {
                nums1[i] = nums2[cursor2--];
            }
        }
    }
}
```
思路一：利用快速排序算法
思路二：
![image](https://user-images.githubusercontent.com/53039828/166091898-cff9e3df-3a99-4706-b0cf-f38972e883d0.png)
利用双指针的思路：两个指针分别指向两个数组起始处，比较两个指针处的值，较小的值移到临时数组中，并把指针往后移动一个。
思路三：
![image](https://user-images.githubusercontent.com/53039828/166135996-08fc3426-b8ff-416a-af42-f184748a1b8b.png)
基于思路二，其时间和空间复杂度是O(m+n),因为开辟了额外的空间，考虑优化空间复杂度，既然要求不再使用额外的空间，肯定是基于目前提供的空间，那就是nums1数组存在着后半部分的剩余空间，怎么才能利用后半部分呢？我们考虑还是还是利用双指针的方法，只不过这次我们采用倒叙的方式，把大的拿出来，从nums1数组的最后开始放。这样就能保证：即利用了nums1的空间，又不会丢失nums1的前半部分数据。

## 2.3 移动零
题目：给定一个数组 nums，编写一个函数将所有 0 移动到数组的末尾，同时保持非零元素的相对顺序。
``` java
 //思路一
class Solution {
    public void moveZeroes(int[] nums) {
        for (int i = 0; i < nums.length-1; i++) {
            for (int j = 0; j <nums.length-i-1; j++) {
                if (nums[j] == 0){
                    int temp = nums[j+1];
                    nums[j+1] = nums[j];
                    nums[j] = temp;
                }
            }
        }
    }
}
//思路二：
class Solution {
   public void moveZeroes(int[] nums) {
        int j = 0;
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] != 0){
                nums[j++] = nums[i];
            }
        }
        for (int i = j; i < nums.length; i++) {
            nums[i] = 0;
        }
    }
}
```
思路一：类似于冒泡排序，遇到0就和下一个元素进行交换。
思路二：双指针思路：思路一是挨个将0移动到最后面，思路二是考虑将非零的元素挨个往前移动，怎么挨个往前移动呢，我们首先利用一个i指针遍历数组，再拿一个指针j，这个指针作用是：当i指针遇到一个非零的元素时，将i处的值放到j处，也就是覆盖j处的值，同时j往后移动一位，这样当i遍历完成之后，就将数组中的所有非零元素放到的前n位，此时j的位置为n+1，我们只需要再遍历一遍，将j及j往后的元素置为0即可。

## 2.4 找到数组中所有消失的数字（不额外开辟空间）
题目：给你一个含 n 个整数的数组 nums ，其中 nums[i] 在区间 [1, n] 内。请你找出所有在 [1, n] 范围内但没有出现在 nums 中的数字，并以数组的形式返回结果。

``` java
//思路一：
class Solution {
    public List<Integer> findDisappearedNumbers(int[] nums) {
        List<Integer> result = new ArrayList<>();
        for (int i = 0; i < nums.length; i++) {
            int  x = (nums[i] -1) % nums.length;
            nums[x] = nums[x] + nums.length;
        }
        for (int i = 0; i < nums.length; i++) {
            if (nums[i]<= nums.length){
                result.add(i+1);
            }
        }
        return result;
    }
}
//思路二：
class Solution {
    public List<Integer> findDisappearedNumbers(int[] nums) {
        List<Integer> res = new ArrayList<>();
        int i = 0;
        while (i < nums.length) {
            if (nums[i] == i + 1) {
                i++;
                continue;
            }
            int idealIdx = nums[i] - 1;
            if (nums[i] == nums[idealIdx]) {
                i++;
                continue;
            }
            int tmp = nums[i];
            nums[i] = nums[idealIdx];
            nums[idealIdx] = tmp;
        }
        for (int j = 0; j < nums.length; j++) {
            if (nums[j] != j + 1) {
                res.add(j + 1);
            }
        }
        return res;
    }
}
```

思路一：如果可以额外开辟空间的话，这个题目将会变的很简单，我们可以将数组数据放进Set或者Map中，遍历从1到n，利用contains方法得出消失的数字。但是不能开辟新的空间，首先可以确定的是，数组的元素值在[1, n] 内，我们利用这一特性，每一个元素值-1后，充当数组的下标，我们将这些下标出的元素值进行修改，都增加n的大小，将数组中的元素值都修改后，消失的数字-1处的值一定是小于等于n的。但是上面的思路存在一个问题，我们在循环的过程中，增加n的操作后，有可能会出现数组越界的问题，所以我们的想一个办法，保证增加n后还是能定位到数组内而不至于越界。我们可以采用(nums[i]-1+n)%n和nums[i]-1是一样的值。对于第 i 个数字 nums[i]，位置 (nums[i] - 1) % n 的位置增加 n，这样不会覆盖原数组，因为 (nums[i] - 1) % n = (nums[i] - 1 + n) % n，这样如果最后遍历完数组，nums[i] 小于等于 n，就是数组中消失的数字。
<img width="1078" alt="image" src="https://user-images.githubusercontent.com/53039828/166198959-52dd86da-3ba0-4c13-a5ee-a4afbf87eb39.png">

思路二：我们可以将数组中的元素放到它应该在的位置上，什么是应该在的位置呢？就是num[i] = i+1。比如一个元素值为3，那它的下标值就为2。我们就对这个数组进行位置的重新摆放，摆放的思路：循环过程中，判断i处的值是不是i+1，如果是继续循环，不是的话，判断nums[i]-1处（也就是将要被换到那个位置处）的值是不是i+1，如果是，继续循环，不是的话，进行交换。
<img width="814" alt="image" src="https://user-images.githubusercontent.com/53039828/166211500-a564c4cf-f8d5-45f4-92b4-4f6f77d9a3e6.png">

## 2.5 找到数组中的重复数字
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

备注：其实2.4与2.5两个题目很相似，首先都是数组问题，并且通过将数组元素值本身作为下标的方式，进行数据元素的搬运。在搬运的过程中去获取得到，数组中重复的元素或者是确实的元素，根据代码可以看出来，2.5的解决思路其实就是2.4解决思路二的一部分，2.4是将所有的元素搬运完之后去发现缺失的数组，2.5是在搬运的过程中发现重复的数字。


# 排序专题
<img width="737" alt="image" src="https://user-images.githubusercontent.com/53039828/166416209-3f735902-d6fa-4f69-a17d-fc2ba194810b.png">

## 3.1 冒泡排序
思想：对一个数组做循环，从头开始，按个比较两个相邻的数字，前者大于后者，则交换，在第一个遍循环做完之后，可以保证最大的数字放在了数组最后，这样再进行第二遍循环。将第二大的树放到数组底数第二个位置，直到所有数据排序完成。
``` java
public int[] bubbleSort(int[] arr){
        for (int i = 0; i < arr.length-1; i++) {
            for (int j = 0; j < arr.length - i-1; j++) {
                if (arr[j] > arr[j+1]){
                    int temp = arr[j];
                    arr[j] = arr[j+1];
                    arr[j+1] = temp;
                }
            }
        }
        return arr;
    }
```
## 3.2 选择排序
思想：给定数组：int[] arr,第一趟排序，在待排序的arr[0]~arr[n]中找出最小值及最小值对应的下标，最小值与arr[0]进行交换，第二趟循环，在待排序的arr[1]~arr[n]中找出最小值及最小值对应的下标，最小值与arr[1]进行交换，依次类推
``` java
public int[] bubbleSort(int[] arr){
        for (int i = 0; i <arr.length; i++) {
            int min = arr[i];
            int minIndex = i;
            for (int j = i; j < arr.length; j++) {
                if (arr[j] <= min){
                    min = arr[j];
                    minIndex = j;
                }
            }
            int temp = arr[i];
            arr[i] = min;
            arr[minIndex] = temp;
        }
        return arr;
    }
```

## 3.3 直接插入排序
思想：
``` java
```

## 3.4 希尔排序
思想： 
``` java

```
## 3.5 归并排序
思想：归并排序是将一个集合分成两部分:part1和part2，分别对part1和part2进行排序(使用递归法，直到子集合的大小为1，则停止将集合拆分，此时因为子集合中只有一个元素，所以，这个子集合也就相当于已经拍好了顺序)，最后将这两部分排好顺序的集合合并为一。 
在编写代码的时候有几个注意点： 
1如何将集合分成两部分，各大小都为多少？
集合的第一部分为list.length/2;集合的第二部分为list.length-list.length/2; 
2.集合的递归调用什么时候停止？
当子集合的大小为1时，则停止对集合划分，故在方法的一开始应该加上一个判断
If(list.lenght>1){
} 
``` java
public void mergeSort(int[] list){
        if (list.length>1){
            int[] half1 = new int[list.length/2];
            int[] half2 = new int[list.length-list.length/2];

            System.arraycopy(list,0,half1,0,half1.length);
            mergeSort(half1);

            System.arraycopy(list,list.length/2,half2,0,half2.length);
            mergeSort(half2);

            int[] temp = merge(half1,half2);
            System.arraycopy(temp,0,list,0,temp.length);
        }
    }

    private int[] merge(int[] half1, int[] half2) {
        int[] temp = new int[half1.length+half2.length];
        int index1 = 0;
        int index2 = 0;

        for (int i = 0; i < temp.length; i++) {
            if (index1 >= half1.length){
                temp[i] = half2[index2++];
            }else if (index2 >= half2.length){
                temp[i] = half1[index1++];
            }else if(half1[index1] > half2[index2]){
                temp[i] = half2[index2++];
            }else {
                temp[i] = half1[index1++];
            }
        }
        return temp;
    }
```
## 3.6 快速排序
思想：
假设对以下10个数进行快速排序：
<img width="983" alt="image" src="https://user-images.githubusercontent.com/53039828/167284849-82a84e9a-f963-4dc7-8103-e17e2c900a04.png">
我们先模拟快速排序的过程：首先，在这个序列中随便找一个数作为基准数，通常为了方便，以第一个数作为基准数
<img width="984" alt="image" src="https://user-images.githubusercontent.com/53039828/167284865-65e05886-1335-49f1-a426-0a0c636f5271.png">
在初始状态下，数字6在序列的第1位。我们的目标是将6挪到序列中间的某个位置，假设这个位置是k，现在就需要寻找这个k，并且以第k位为分界点，左边的数都≤ 6；右边的数都≥ 6.那么如何找到这个位置k呢？
我们要知道，快速排序其实是冒泡排序的一种改进，冒泡排序每次对相邻的两个数进行比较，这显然是一种比较浪费时间的。
而快速排序是分别从两端开始”探测”的，先从右往左找一个小于6的数，再从左往右找一个大于6的数，然后交换他们。这里可以用两个变量i和j,分别指向序列最左边和最右边。我们为这两个变量起个好听的名字“哨兵i”和“哨兵j”。刚开始的时候让哨兵i指向序列的最左边，指向数字6。让哨兵j指向序列的最右边，指向数字8。
<img width="976" alt="image" src="https://user-images.githubusercontent.com/53039828/167284910-8865e18a-b47e-46f3-b37c-6feb43ab1077.png">
首先哨兵j开始出动。因为此处设置的基准数是最左边的数，所以需要让哨兵j 先出动，这一点非常重要。哨兵j一步一步地向左挪动（即j = j − 1 ），直到找到一个小于6的数停下来。接下来哨兵i 再一步一步向右挪动（即i = i + 1 ），直到找到一个数大于6的数停下来。最后哨兵j停在了数字5面前，哨兵i停在了数字7面前。
<img width="980" alt="image" src="https://user-images.githubusercontent.com/53039828/167284958-89863ebe-d712-4f40-b69d-a9a3b6a74db3.png">
现在交换哨兵$i$和哨兵$j$所指向的元素的值。交换之后的序列如下。
<img width="973" alt="image" src="https://user-images.githubusercontent.com/53039828/167284980-4bca0e2c-01d2-42f6-9bdc-a954175c12b3.png">
到此，第一次交换结束。接下来开始哨兵j继续向左挪动（再友情提醒，每次必须是哨兵j先出发）。他发现了4 < 6停下来。哨兵i也继续向右挪动的，他发现了9 > 6 ，停下来。此时再次进行交换，交换之后的序列如下。
<img width="978" alt="image" src="https://user-images.githubusercontent.com/53039828/167285000-34760bef-c848-4dce-b5a2-f1c84e116f82.png">
第二次交换结束。哨兵j 继续向左挪动，他发现了3 < 6 又停下来。哨兵i 继续向右移动，此时哨兵i 和哨兵j 相遇了，哨兵i 和哨兵j都走到3面前。说明此时“探测”结束。我们将基准数6和3进行交换。交换之后的序列如下。
<img width="987" alt="image" src="https://user-images.githubusercontent.com/53039828/167285010-311dcb8d-8126-4473-bd98-a1b934270075.png">
现在我们将第一轮“探测"结束后的序列，以6为分界点拆分成两个序列，左边的序列是“3 1 2 5 4”，右边的序列是“9 7 10 8”。接下来还需要分别处理这两个序列。因为6左边和右边的序列目前都还是很混乱的。不过不要紧，我们已经掌握了方法，接下来只要模拟刚才的方法分别处理6左边和右边的序列即可。
``` c++
//思路一：
void Quick_Sort(int *arr, int begin, int end){
    if(begin > end)
        return;
    int tmp = arr[begin];
    int i = begin;
    int j = end;
    while(i != j){
        while(arr[j] >= tmp && j > i)
            j--;
        while(arr[i] <= tmp && j > i)
            i++;
        if(j > i){
            int t = arr[i];
            arr[i] = arr[j];
            arr[j] = t;
        }
    }
    arr[begin] = arr[i];
    arr[i] = tmp;
    Quick_Sort(arr, begin, i-1);
    Quick_Sort(arr, i+1, end);
}
```
思路二与思路一的区别在于：在第一轮的探测中，当右侧的j开始从右往左寻找的过程中，遇到第一个低于基准值的数字之后，就将这个数字复制到了基准值的坑位了（不用担心基准值被覆盖，因为以及提前记下了），此时j的位置变成了下一个坑位，等待着左侧i遇到第一个大于基准值的数字后，放在此位置。
``` java
//思路二：
public static void quickSort(int[] arr) {
        int low = 0;
        int high = arr.length-1;
        quickSort(arr,low,high);
    }
    private static void quickSort(int[] arr, int low, int high) {
        //递归结束条件
        if(low < high){
            //分区操作，将一个数组分成两个分区，返回分区界限索引
            int index = partition(arr,low,high);
            //对左分区进行快排
            quickSort(arr,low,index-1);
            //对右分区进行快排
            quickSort(arr,index+1,high);
        }
    }
    
    private static int partition(int[] arr, int low, int high) {
        //指定左指针i和右指针j
        int i = low;
        int j= high;

        //将第一个数作为基准值。挖坑
        int x = arr[low];

        //使用循环实现分区操作
        while(i<j){
            //1.从右向左移动j，找到第一个小于基准值的值 arr[j]
            while(arr[j]>=x && i<j){
                j--;
            }
            //2.将右侧找到小于基准数的值加入到左边的（坑）位置， 左指针想中间移动一个位置i++
            if(i<j){
                arr[i] = arr[j];
                i++;
            }
            //3.从左向右移动i，找到第一个大于等于基准值的值 arr[i]
            while(arr[i]<x && i<j){
                i++;
            }
            //4.将左侧找到的打印等于基准值的值加入到右边的坑中，右指针向中间移动一个位置 j--
            if(i<j){
                arr[j] = arr[i];
                j--;
            }
        }

        //使用基准值填坑，这就是基准值的最终位置
        arr[i] = x;//arr[j] = y;
        //返回基准值的位置索引
        return i; //return j;
    }
```
## 3.7 堆排序
思想：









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
```
思路一：自己首先想到的是采用累加法计算0~n的和，在去减去数组中所有值，剩下的就是所求结果。时间复杂度o(n),空间复杂度o(1).
思路二：**排序数组中的搜索问题，首先想到 `二分法` 解决**
根据题意，数组可以按照以下规则划分为两部分。
左子数组： nums[i]  = i
右子数组： nums[i] != i 
缺失的数字等于 “右子数组的首位元素” 对应的索引；因此考虑使用二分法查找 “右子数组的首位元素”

<img width="489" alt="image" src="https://user-images.githubusercontent.com/53039828/160267350-a4d5e68d-a254-4beb-98df-96fe507fb781.png">

# 9、topN问题


