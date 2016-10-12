Given two words (beginWord and endWord), and a dictionary's word list, find the length of shortest transformation sequence from beginWord to endWord, such that:

1. Only one letter can be changed at a time
2. Each intermediate word must exist in the word list

For example,
```
Given:
beginWord = "hit"
endWord = "cog"
wordList = ["hot","dot","dog","lot","log"]
As one shortest transformation is "hit" -> "hot" -> "dot" -> "dog" -> "cog",
return its length 5.
```
Note:

* Return 0 if there is no such transformation sequence.
* All words have the same length.
* All words contain only lowercase alphabetic characters.

解题思路为Dijkstra's algorithm，类似BFS。

可以采用queue来实现。
可以把只差一个字母的word视作有一条edge相连。
首先把第一层的元素放入queue，然后把第二层元素放入queue，以此类推。

```java
public class Solution {
    public int ladderLength(String beginWord, String endWord, Set<String> wordList) {
        Queue<String> queue = new LinkedList<>();
        queue.offer(beginWord);
        wordList.remove(beginWord);
        int length = 1;
        while(!queue.isEmpty()) {
            int size = queue.size();
            for(int i = 0; i < size; i++) {
                String str = queue.poll();
                if(str.equals(endWord)) return length;
                for(int j = 0; j < str.length(); j++) {
                    for(char ch = 'a'; ch <= 'z'; ch++) {
                        char[] chars = str.toCharArray();
                        if(chars[j] == ch) continue;
                        chars[j] = ch;
                        String word = new String(chars);
                        if(wordList.contains(word)) {
                            queue.offer(word);
                            wordList.remove(word);
                        }
                    }
                }
            }
            length++;
        }
        return 0;
    }
}
```

