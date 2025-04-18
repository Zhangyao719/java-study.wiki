## 数据结构
### 链表
链表中的节点是独立的对象，在内存中不是连续的，每个节点包含数据值和下一个节点的地址。

![画板](https://cdn.nlark.com/yuque/0/2025/jpeg/29092218/1744811727798-a6f92e72-f3e0-49b6-8333-6eba25917e4f.jpeg)

+ 查询慢，无论查询哪个数据都要从头开始找；
+ 列表增删相对快，不需要重新迁移排序，尤其对首尾元素进行增删改查的速度是最快的；

#### 手写单链表
```java
import java.util.StringJoiner;

public class MyLinkedList<E> {
    private int size = 0;

    MyLinkedList.Node first; // 头指针

    // 定义内部节点类，用于创建节点对象，封装节点数据和下个节点对象的地址
    public static class Node<E> {
        E item; // 当前节点
        Node<E> next; // 下个节点

        public Node(E item, Node<E> next) {
            this.item = item;
            this.next = next;
        }
    }

    public boolean add(E e) {
        // 维护单链表
        // 第一个节点或最后一个节点
        // 创建节点对象，封装这个数据
        Node<E> newNode = new Node<>(e, null);

        // 判断这个节点是否是第一个节点
        if (first == null) {
            first = newNode;
        } else {
            // 把这个节点加入到当前最后一个节点的下一个位置
            // 如何找到最后一个节点对象
            Node<E> temp = first;
            while (temp.next != null) {
                temp = temp.next;
            }
            temp.next = newNode;
        }
        size++;
        return true;
    }

    @Override
    public String toString() {
        StringJoiner sj = new StringJoiner(",", "[", "]");
        Node<E> temp = first;
        while (temp != null) {
            sj.add(temp.item + "");
            temp = temp.next;
        }
        return sj.toString();
    }

    public int size() {
        return size;
    }
}
```

### 栈
先进后出，后进先出

### 二叉树
结构：父节点 → 值 → 左子节点地址、右子节点地址；

红黑树是一种自平衡的二叉树，数据小的往左边，数据大的往右边；

### 哈希表
哈希表是一种增删改查数据性能都比较好的数据结构。

#### 数组 + 链表
JDK8 之前，哈希表 = 数组 + 链表；

1. 创建一个默认长度 16 的数组，默认加载因子为 0.75，数组名 table；
+ 16 * 0.75 = 12，即长度沾满 12 个时，开始扩容。16 变成 32，然后重新迁移数据。
2. 使用**元素的哈希值**对**数组的长度做运算**计算出应存入的位置；
3. 判断当前位置是否为 null，如果是 null 直接存入；
4. 如果不为 null，表示有元素，则调用 `equals`方法比较，相等则不存，不相等则存入数组；
+ JDK8 之前，新元素存入数组，占老元素位置，老元素挂在下面（形成链表）；
+ JDK8 之后，新元素直接挂在老元素下面（形成链表）；

#### 数组 + 链表 + 红黑树
JDK8 之后，哈希表 = 数组 + 链表 / 红黑树；

当链表长度超过 8，且数组长度 >= 64 时，自动将链表转成红黑树；

## 算法
### 一、排序
#### 冒泡排序
每次从数组中找出最大值放在数组的后面。

```java
public class Bubble {
    // 目标:完成冒泡排序的代码实现。
    public static void main(String[] args) {
        // 1、定义一个数组
        int[] arr = {5, 2, 3, 1};

        // 2、定义一个循环控制冒几轮.
        for (int i = 0; i < arr.length - 1; i++) {
            // 轮数(i)    每轮的次数   j 的占位
            // 第一轮0        3        0 1 2
            // 第二轮1        2        0 1
            // 第三轮2        1        0

            // 3、内部循环要控制每轮比较几次
            for (int j = 0; j < arr.length - i - 1; j++) {
                //14、判断当前位置j是否大于其后一个位置处的数据，若较大，则交换

                if (arr[j] > arr[j + 1]) {
                    //5、定义一个临时变量记住后一个位置处的数据
                    int temp = arr[j + 1];
                    //6、把前一个位置处的数据赋值给后一个位置处
                    arr[j + 1] = arr[j];
                    //7、把后一个位置原来的数据赋值给前一个位置处
                    arr[j] = temp;
                }
            }
        }

        System.out.println("arr = " + Arrays.toString(arr));
    }
}

```

#### 选择排序
```java
public class Selection {
    public static void main(String[] args) {
        int[] arr = {5, 2, 3, 1};

        for (int i = 0; i < arr.length - 1; i++) {
            // 轮数(i)    每轮的次数   j 的占位
            // 第一轮0        3        1 2 3
            // 第二轮1        2        2 3
            // 第三轮2        1        3

            // 定义一个变量，记住本轮最小值对应的索引
            int min = i;

            for (int j = i + 1; j < arr.length; j++) {
                if (arr[j] < arr[min]) {
                    min = j;
                }
            }

            if (min != i) {
                int temp = arr[i];
                arr[i] = arr[min];
                arr[min] = temp;
            }
        }

        System.out.println("arr = " + Arrays.toString(arr));
    }
}

```

### 二、查找
#### 二分法
1. 数据中的数据必须有序；
2. 每次排除一半的数据，查询性能明显提高

```java
public class Test {
    public static void main(String[] args) {
        int[] arr = { 7, 23, 79, 81, 103, 127 };
        int index = binarySearch(arr, 170);
        System.out.println(index > 0 ? "查找的元素的对应索引：" + index : "未找到");
    }

    public static int binarySearch(int[] arr, int target) {
        // 1. 定义头尾指针
        int left = 0;
        int right = arr.length - 1;

        // 2. 开始折半查询
        while(left <= right) {
            // 3. 取中间索引
            int middle = (left + right) / 2;

            // 4. 判断当前要找的数据，与中间位置处的数据大小情况
            if (target > arr[middle]) {
                // 5. 往右边找，左边指针变更为 = 中间位置 + 1
                left = middle + 1;
            } else if (target < arr[middle]) {
                // 6. 往右边找，右边边指针变更为 = 中间位置 - 1
                right = middle - 1;
            } else {
                return middle;
            }
        }
        return -1;
    }
}
```



