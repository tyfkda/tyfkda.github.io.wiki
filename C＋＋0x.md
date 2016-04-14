### for
```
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
```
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