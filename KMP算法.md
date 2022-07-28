```
private int[] buildNext(String pattern) {
    int[] next = new int[pattern.length()];
    for (int i = 1; i < next.length; i++) {
        int len = next[i - 1];
        while (len >= 1 && pattern.charAt(i) != pattern.charAt(len)) {
            len = next[len - 1];
        }
        if (len > 0) {
            next[i] = len + 1;
        } else {
            next[i] = pattern.charAt(i) == pattern.charAt(0) ? 1 : 0;
        }
    }
    return next;
}

private boolean search(String s, String pattern, int[] next) {

    int i = 0, j = 0;
    while (i < s.length()) {
        if (s.charAt(i) != pattern.charAt(j)) {
            if (j == 0) {
                i++;
            } else {
                j = next[j - 1];
            }
        } else {
            i++;
            j++;
        }
        if (j == pattern.length()) {
            return true;
        }
    }
    return false;
}
```