# 함수

- 함수는 데이터를 받아 처리후 새로운 데이터를 생성해내는 프로시저이다.
- 함수는 `fn` 구문으로 생성할 수 있다.

  ```clojure
(fn [x y] (+ x y))
```

- `fn`은 여러개의 파라미터를 받을 수 있다.
- `fn`은 첫번째 파라미터로 함수의 파라미터로 사용할 벡터를 받는다. 벡터 안에는 함수에서 참조할 심볼이 나열된다.
- `fn`은 두번째 번째 파리미터부터는 함수안에서 리스트형태의 실행될 클로저 코드를 받는다.
- `fn`의 마지막 파라미터 코드 리스트의 실행 결과가 함수의 리턴 값이 된다.
- 함수는 값 처럼 다룰 수 있다.
- 함수는 `()`구문의 첫번째 위치함으로서 Evaluation되고 그 뒤에오는 목록들은 파라미터로 넘겨진다.

  ```clojure
((fn [x y] (+ x y)) 1 2)
=> 3
```

- 함수를 만드는 편리한 구문이 `#()` 구문이 있다.

  ```clojure
(fn [name] (println name))
; 는 아래와 같이 줄일 수 있다.
#(println %)

(fn [x y] (+ x y))
; 는 아래와 같이 줄일 수 있다.
#(+ %1 %2)
```

# var, 바인딩, 네임스페이스

## var

- 값을 이름(심볼)으로 사용하려면(`30`을 `level`이라는 이름으로 사용하려면) var라는 공간에 저장해야한다.
- var에 바인딩하려면 `def`라는 구문을 사용한다. 

  ```clojure
(def level 30)
```

- 심볼을 Evaluation하면 심볼에 연결된 var의 값을 사용할 수 있다.
  
  ```clojure
level
=> 30
```

- 함수도 다른 값과 같기 때문에 함수에 var를 연결할 수 있다.

  ```clojure
(def sum (fn [x y] (+ x y)))
(sum 1 2)
=> 3
```

- 함수를 바인딩은 자주 사용하기 때문에 `defn`이라는 편리한 구문을 제공한다.

  ```clojure
(defn sum [x y] (+ x y))
(sum 1 2)
=> 3
```

- var는 스래드별로 분리된다.
- var에는 메타정보를 포함할 수 있다.
- var는 동적으로 다시 바인딩 될 수 있다.

## 네임스페이스

- `ns`와 뒤에 이름으로 네임스페이스를 변경할 수 있다. 기존에 이름으로 네임스페이스가 있다면 변경되고 없다면 새로 생긴다. 이름은 심볼을 사용하면 되는데 그냥 사용하면 해당 심볼에 바인딩된 var를 Evaluation 하려고하기 때문에 Evaluation 되지 않게 `quote` 해준다.

  ```clojure
(ns 'hello)
; 여기 부터는 hello 네임스페이스
(ns 'world)
; 여기 부터는 world 네임스페이스
```

- var는 이름(심볼)과 네임스페이스를 가지고 바인딩되기 때문에 네임스페이스가 다르면 같은 이름을 가질 수 있다.
- 다른 네임스페이스에 있는 var를 사용하려면 해당 네임스페이스를 사용하기위해 `require`를 해주고 `네임스페이스/이름` 형태로 사용한다.
  ```clojure
(ns 'hello)
(def message "hello")
(ns 'world)
(def message "world")
(require 'hello)
hello/message
=> hello
message
=> world
```

## 바인딩

- var는 `def`외에 함수의 파라미터로 생성되기도 한다. 

  ```clojure
(defn sum [x y] (+ x y))
```

- 위 예제에서 `sum` 함수를 호출 할때 `x`와 `y`라는 var가 생성되고 함수 안에서만 제한적인 스코프로 사용할 수 있다.
- 또 다른 바인딩의 예로 `let` 구문을 사용하면 제한적 스코프로 var를 만들 수 있다.

  ```clojure
(let [x 1 y 2] (+ x y))
=> 3
```

- 위의 예제에서 `let` 구문 안에서만 사용할 수 있는 `x`와 `y` var를 만들고 각각 `1`, `2` 값을 연결 했다.

## 매크로

- 함수와 비슷하게 파라미터와 실행 구문을 가지지만 컴파일 타임에 코드로 치환된다.
- `defmacro`라는 구문으로 생성한다.

  ```clojure
(defmacro sum [x y] `(+ ~x ~y))
(sum 1 2)
; 컴파일 시점에 (+ 1 2) 코드로 치환된다.
```

- 클로저의 기본적으로 제공하는 많은 부분이 매크로로 정의 되어 있다. 예를 들면 앞에 나온 `fn`도 매크로인데 만약 메크로가 아니라면 뒤에 나오는 파라미터인 `[x y]`와 같은 구문에 바로 Evaluation 되려고 시도하고 `x`와 `y`는 바인딩되지 않은 심볼이기 때문에 에러가 날것이다. 

  ```clojure
(defn my-fn [param body] nil)

(my-fn [x y] (+ x y))
=> CompilerException java.lang.RuntimeException: Unable to resolve symbol: x in this context, compiling:(NO_SOURCE_PATH:1:1) 
```

## 조건

`if`라는 매크로로 조건에 따라 어떤 값을 가지는지에 대한 구문을 만들 수 있다.

```clojure
  (if ture "O" "X")
=> O
(if false "O" "X")
=> X
(def running? true)
(if running? "O" "X")
=> O
(if (= 1 0) "O" "X")
=> X
```

## 예제

```clojure
(def config {:production {:host "123.123.123.123"
                          :port 1234}
             :development {:host "127.0.0.1"
                          :port 9999}})

(def create-url [scheme host port]
  (str scheme "://" host ":" port))

(def scheme-of [env]
  (if (= :production env)
    "https"
    "http"))

(def url [env conf]
  (create-url (scheme-of env) (:host conf) (:port conf)))

(url (:production config))
=> http://123.123.123.123:1234
```