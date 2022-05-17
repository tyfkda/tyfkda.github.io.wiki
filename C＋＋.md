## 自分のメモ

  * [C++でのクラスの前方参照とunique_ptr](https://tyfkda.github.io/blog/2017/06/15/unique_ptr-forward-decl.html)

## 参考

  * [ゲーム開発者のための C++11/C++14](http://www.slideshare.net/Reputeless/c11c14)
  * [ゲーム開発者のための C++11～C++20, 将来の C++ の展望](https://speakerdeck.com/cpp/cedec2020)
  * [最新のC++(2022) 5分でわかるC++のトレンド - tfcon-2022-cpp](https://speakerdeck.com/cpp/tfcon-2022-cpp)
  * [おっさんのためのModernC++入門ガイド(草稿) - dec9ue's diary](https://dec9ue.hatenablog.com/entry/2021/03/13/124818)

## Tips

### array length

```cpp
template <typename TYPE, std::size_t SIZE>
constexpr std::size_t array_size(const TYPE (&array)[SIZE]) {
    return SIZE;
}
```

  * [» C++で静的配列の要素数を求めるテンプレート関数 TECHSCORE BLOG](http://www.techscore.com/blog/2013/02/08/how-to-calculate-array-length-in-c-and-cpp/)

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