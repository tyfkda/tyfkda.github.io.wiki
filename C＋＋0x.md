## 自分のメモ

  * [C++でのクラスの前方参照とunique_ptr \| Kludge factory](https://tyfkda.github.io/blog/2017/06/15/unique_ptr-forward-decl.html)

## 参考

  * [ゲーム開発者のための C++11/C++14](http://www.slideshare.net/Reputeless/c11c14)
  * [» C++で静的配列の要素数を求めるテンプレート関数 TECHSCORE BLOG](http://www.techscore.com/blog/2013/02/08/how-to-calculate-array-length-in-c-and-cpp/)

## Tips

### array length

```cpp
template <typename TYPE, std::size_t SIZE>
std::size_t array_length(const TYPE (&array)[SIZE]) {
    return SIZE;
}
```

### for

```cpp
  #include <vector>
  #include <iostream>
  using namespace std;

  int main() {
    vector<int> v = { 1, 2, 3 };
    for (auto x : v) {
      cout << x << endl;
    }
  }
```

### lambda function

```cpp
  #include <algorithm>
  #include <iostream>
  #include <vector>
  using namespace std;

  void print_if(std::function<bool(int)> f, const std::vector<int>& v) {
    for (auto x : v) {
      if (f(x))
        cout << x << endl;
    }
  }

  int main() {
    vector<int> v = { 1, 2, 3, 4, 5 };
    auto it = find_if(v.begin(), v.end(), [](int x) { return x % 3 == 0; });
    if (it != v.end())
      cout << *it << endl;
    else
      cout << "Cannot find" << endl;

    print_if([](int x) { return x % 3 == 0; }, v);
  }
```

.