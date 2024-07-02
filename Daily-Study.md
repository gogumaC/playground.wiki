
## Quiz

- Q1. 코루틴의 특징에 대해 설명하시오. 
- Q2. 뷰모델에서 네트워크 요청을 보내는 함수 `makeRequest()`를 실행시키는 코드를 작성하시오
- Q3. 뷰모델 메인스레드에서 호출되는 main-safety function인 requestLogin()함수를 작성하시오
- Q4. Dispatcher.IO스레드 내에서 동작하는 코루틴에 또 Dispatcher.IO스레드를 동작시키면?
- Q. 다음 코드를 실행시켰을때 출력 결과물을 쓰시오
    ```kotlin
    fun main(){
        println("A")
        runBlocking {
            println("B")
            launch{
                fetchDocs()
            }
            println("C")
        }
        println("D")
    }

    suspend fun fetchDocs(){
        println("E")
        val result=getImage()
        println(result)
    }

    suspend fun getImage():String{
        println("F")
        delay(1000)
        return "G"
    }
    ```
- Q.Disptcher의 종류와 각 역할에 대해 쓰시오

- Q. launch와 async의 차이점에 대해 쓰시오

- Q. coroutineScope와 시작함수에 대해 설명하시오

- Q. parallel discomposition에 대해 설명하시오

- Q. structured concurrency에 대해 설명하시오

- Q. CoroutineScope, Job, CoroutineContext에 대해 설명하시오

- Q. CoroutineContext의 구성요소에 대해 설명하고 아래 조건의 coroutineContext를 가지는 코루틴을 만드는 코드를 작성하시오.

    ```markdown
    - 코루틴에 새 Job을 할당
    - Dispatcher.IO에서 실행
    - 코루틴 이름은 "CoroutineTest"
    ```

## Answer

- Q1. 코루틴의 특징에 대해 설명하시오. 

    ```markdown
    1. 경량성

    기존에는 백그라운드 작업을 위해 해당 스레드를 통째로 block해야했지만, 코루틴을 활용하면 스레드를 block하지 않고 해당 작업이 진행되는 코루틴만 일시정지하여 오버헤드가 적음
    
    2. 메모리 누수 방지 (structured concurrency)

    코루틴은 지정된 스코프 내에서 관리되므로 메모리 누수에 비교적 안전함
    
    3. cancel 기본 지원

    4. jetpack 통합
    ```

<br>

- Q2. 뷰모델에서 네트워크 요청을 보내는 함수 `makeRequest()`를 실행시키는 코드를 작성하시오

    ```kotlin
    //뷰모델이므로 viewModelScope사용
    //네트워크 요청이므로 Dispatcher.IO사용

    viewModelScope.launch(Dispatcher.IO){
        makeRequest()
    }

    ```

<br>

- Q3. 뷰모델 메인스레드에서 호출되는 main-safety function인 requestLogin()함수를 작성하시오

    ```kotlin
    suspend fun requestLogin()=withContext(Dispatcher.IO){
        //login task
    }
    ```

<br>

- Q. withContext()
    - 코루틴이 동작하는 스레드 변경

<br>

- Q. suspend function
    - 해당 함수를 코루틴 스코프내에서만 실행할 수 있도록 강제하는 키워드

<br>

- Q. 다음 코드를 실행시켰을때 출력 결과물을 쓰시오

    ```kotlin
    fun main(){
        println("A") 
        runBlocking { //runBlocking을 통해 스레드가 block되므로 해당 스코프가 완료되기 전까지 D가 바로 출력될 수 없음
            println("B") 
            launch{//비동기적으로 실행되므로 아래 C와 병렬적으로 실행됨.
                fetchDocs()
            }
            println("C")
        }
        println("D")
    }

    suspend fun fetchDocs(){
        println("E")
        val result=getImage()
        println(result)
    }

    suspend fun getImage():String{
        println("F")
        delay(1000)
        return "G"
    }
    ```

    A -> B -> C -> E ->  F -> G -> D 순으로 실행됨.

<br>

- Q.Disptcher의 종류와 각 역할에 대해 쓰시오
    
    1. `Dispatcher.Main`
        : 메인 스레드에서 동작, UI업데이트 같은 작업 실행
    2. `Dispatcher.IO`
        : 네트워크 통신이나 저장소 탐색 등 IO 작업에 최적화된 스레드에서 동작
    3. `Dispatcher.Default`
        : CPU 집약적인 작업을 수행하는 스레드에서 동작

<br>

- Q. launch와 async를 비교하여 설명하시오
    - 공통점은 둘 다 코루틴을 실행시킴
    - 차이점은 launch는 수행 후 리턴값이 필요없는 작업에 사용되고, async는 리턴값이 필요한 작업에 사용
    - async의 경우 awit()함수를 사용하여 해당 리턴값이 반환될 때까지 코루틴을 정지시킬 수 있음

<br>

- Q. coroutineScope와 시작함수에 대해 설명하시오
    - 코루틴 스코프는 스코프 내의 코루틴을 추적하여 해당 코루틴의 수명을 관리
    - 시작함수는 lanch, async이며, 코루틴을 시작하여 비동기적으로 해당 함수 범위 내의 작업을 실행

<br>

- Q. parallel discomposition에 대해 설명하시오
    
    예를 들어 아래와 같은 함수가 있다고 가정해보자면.

    ```kotlin
        
        suspend fun getA():Int{
            delay(1000)
            return 1
        }

        suspend fun getB():Int{
            delay(1000)
            return 2
        }

        suspend fun sumAB():Int{
            val a=getA() //1초 걸림
            val b=getB() //1초 걸림
            return a+b 
        }

    ```
    `sumAB()`에 걸리는 시간은 `getA()`의 실행시간 + `getB()`의 실행시간인 2초일 것이다.
    왜냐하면 sumAB안에서는 두 함수가 순차적으로 실행되기 때문이다.

    parallel discomposition은 이러한 순차적인 작업을 병렬적으로 각각 실행시켜 실행시간을 줄이는 기법이다.

    ```kotlin
    //...

        suspend fun sumAB():Int{
            val a=async{getA()} //1초 걸림
            val b=async{getB()} //getA와 함께 시작하여 1초 걸림
            return a+b 
        }
    ```
    이렇게 함수를 수정하면 `getA`와 `getB`는 병렬적으로 한꺼번에 실행되어 해당 `sumAB`의 실행시간은 1초가 된다.

<br>

- Q. structured concurrency에 대해 설명하시오
    
    코루틴이 메모리 누수를 제어하는 기법으로 coroutineScope를 사용해 해당 스코프 내부의 코루틴의 수명을 제어한다.

<br>

- Q. CoroutineScope, Job, CoroutineContext에 대해 설명하시오

    - CoroutineScope는 하나 이상의 코루틴을 추적하고 관리한다.
    - Job은 코루틴을 제어하는 객체로, 코루틴이 생성될 때 자동으로 새로운 Job이 할당된다.
    - CoroutineContext는 코루틴의 동작을 정의하는 객체로 CoroutineDispatcher, CoroutineJob, CoroutineName CoroutineExeptionHandler으로 구성되어 있다.

<br>

- 🌟 Q. CoroutineContext의 구성요소에 대해 설명하고 아래 조건의 coroutineContext를 가지는 코루틴을 만드는 코드를 작성하시오.

    ```markdown
    - 코루틴에 새 Job을 할당
    - Dispatcher.IO에서 실행
    - 코루틴 이름은 "CoroutineTest"
    ```

    1. CoroutineDispatcher 
        - 코루틴이 어느 스레드에서 동작하는지에 대한 정보
    2. CoroutineJob
        - 코루틴을 제어하는 객체
        - cancel로 코루틴 취소가능 
        - 새 코루틴 만들면 자동으로 새 job이 할당됨
    3. CoroutineName
        - 디버깅에 유용한 코루틴 이름
    4. CoroutineExceptionHandler
        - 포착되지 않은 예외 처리

    ```kotlin
        CoroutineScope(Dispatcher.IO+Job()+"CoroutineTest")
    ```

<br>
<br>


## 이해가 덜 됐거나 궁금한 부분

- 코루틴 스코프는 보따리 같은건가
    - 지금 생각으로는 맞는거 같다. 스코프를 만든다고 코루틴이 만들어지는게 아니라 launch,async같은 시작함수로 코루틴이 만들어지는 거고 코루틴 스코프는 그렇게 만들어진 코루틴을 관리하는 코루틴 보따리 같은 느낌인것 같다.
- coroutineExceptionHandler에서 처리하는 예외는 async에서 포착못한 것만 의미하는건가
- Dispatcher.IO스레드 내에서 동작하는 코루틴에 또 Dispatcher.IO스레드를 동작시키면?
     - 안해보긴 했는데 같은 스레드에 다른 코루틴 생겨서 비동기적으로 실행될 듯
- 형제 코루틴(같은 depth)이랑 자식 코루틴(해당 코루틴 스코프에서 새로 만든 코루틴)이 뭐가 다를까
    - 이것도 아직 안봤지만 대충 제어 범위가 일단 다를것 같다. 자식 코루틴은 부모 코루틴이 죽으면 다 종료되나?
- CoroutineScope(Job() + Dispatchers.Main) 왜 새로운 Job을 여기에 넣는 것인가!

