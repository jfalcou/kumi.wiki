# Creating `kumi::tuple`

**KUMI** tuple can be created by various means:

## Aggregate construction
The simplest way to construct a `kumi::tuple` is to construct it as an aggregate.

[**Example:**](https://godbolt.org/z/3asT8jajK)
```c++
#include <kumi.hpp>
#include <iostream>

int main()
{
  kumi::tuple<int,double,float,char> t = { 1, 2.3, 4.5f, '6'};
  std::cout << t << "\n";
}
```

**Expected output:**
```bash
( 1 2.3 4.5 6)
```

Of course, you can also let the compiler deduce the proper type of the `kumi::tuple`:

[**Example:**](https://godbolt.org/z/cfqnjs7Po)
```c++
#include <kumi.hpp>
#include <iostream>

int main()
{
  kumi::tuple t = { 1, 2.3, 4.5f, '6' };
  std::cout << t << "\n";
}
```

**Expected output:**
```bash
( 1 2.3 4.5 6)
```

## `make_tuple`

**Synopsis:**
```c++
template <typename... Ts>
[[nodiscard]] constexpr tuple<std::unwrap_ref_decay_t<Ts>...>  make_tuple(Ts&&... ts);
```

Creates a `kumi::tuple` object, deducing the target type from the types of arguments.

[**Example:**](https://godbolt.org/z/cfqnjs7Po)
```c++
#include <kumi.hpp>
#include <iostream>

int main()
{
  auto t = kumi::make_tuple( 1, 2.3, 4.5f, '6');
  std::cout << t << "\n";
}
```

**Expected output:**
```bash
( 1 2.3 4.5 6)
```

#### `tie`

**Synopsis:**
```c++
template <typename... Ts> [[nodiscard]] constexpr tuple<Ts&...> tie(Ts&... ts);
```

Creates a `kumi::tuple` of lvalue references to its arguments.

[**Example:**](https://godbolt.org/z/bWfs7b3ev)
```c++
#include <kumi.hpp>
#include <iostream>

auto generate()
{
  return kumi::tuple{1,2.3,4.56f};
}

int main()
{
  int    i;
  double d;
  float  f;

  kumi::tie( i,d,f ) = generate();

  std::cout << i << " " << d << " " << f << "\n";
}
```

**Expected output:**
```bash
1 2.3 4.56
```

## `forward_as_tuple`

**Synopsis:**
```c++
template <typename... Ts> [[nodiscard]] constexpr tuple<Ts&&...> forward_as_tuple(Ts&&... ts);
```

Constructs a `kumi::tuple` of references to the arguments in `ts`` suitable for forwarding as an
argument to a function. The `kumi::tuple` has rvalue reference data members when rvalues are used
as arguments, and otherwise has lvalue reference data members.

Note that, if the arguments are temporaries, `forward_as_tuple` does not extend their lifetime;
they have to be used before the end of the full expression.

[**Example:**](https://godbolt.org/z/56YW7KKEW)
```c++
#include <kumi.hpp>
#include <iostream>
#include <vector>
#include <string>

template<typename Data>
std::vector<std::string> build(Data d)
{
  return std::vector<std::string> ( kumi::get<0>(d)
                                  , std::move(kumi::get<1>(d))
                                  );
}

int main()
{
  auto v = build( kumi::forward_as_tuple(4,std::string{"the text !"}));

  for(auto const& s : v)
    std::cout << s << "\n";
}
```

**Expected output:**
```bash
the text !
the text !
the text !
the text !
```
