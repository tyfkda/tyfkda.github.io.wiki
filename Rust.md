## Create library

### Source

```rust
#![feature(lang_items)]
#![feature(start)]
#![no_std]
#![feature(panic_handler)]
#![feature(core_panic_info)]

use core::panic::PanicInfo;

#[no_mangle]
pub extern fn add(a: isize, b: isize) -> isize {
  a + b
}

#[lang = "eh_personality"] extern fn eh_personality() {}
#[panic_handler]
pub fn panic_handler(_panic_info: &PanicInfo) -> ! {
  unimplemented!()
}
```

### Compile
```sh
$ rustc -C lto --crate-type="staticlib" <source.rs>
```

  * `lto` : Link Time Optimization

### Call from C

```c
#include <stdio.h>

extern int add(int a, int b);

int main() {
  int a = 1;
  int b = 2;
  int c = add(a, b);
  printf("%d + %d = %d\n", a, b, c);
  return 0;
}
```

//
