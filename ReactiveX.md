## Scheduler
* 작업이 수행될 쓰레드를 지정
* Scheduler 종류
  * Schedulers.single()
    * 단일 쓰레드를 사용
  * Schedulers.trampoline()
    * 현재 쓰레드에 무한한 크기의 큐를 생성하는 스케줄러
    * 등록된 작업들은 이전의 작업이 수행이 완료된 후에 실행됨.
  * Schedulers.newThread()
    * 각 옵저버블이 활성 상태가 되면 그때마다 새 쓰레드를 만들어서 사용
    * 쓰레드를 만드는 비용도 들고, 만든 쓰레드를 재활용하지도 않음.
    * 쓰레드 생성 수에 제한을 두지 않음.
  * Schedulers.io()
    * 네트워크 요청, 파일 시스템 접근 등 IO 관련 작업 부하에 적합.
    * 초기 풀은 하나의 워커로 시작하고 가용 워커가 없는 경우 새로운 워커가 생성 됨. (워커는 재활용됨)
    * 풀의 크기에 제한이 없어 주의해야 함.
    * 사용하지 않는 워커는 60초 후에 제거 됨. 
  * Schedulers.computation()
    * 워커 풀에 의해 지원된다는 점은 io 스케줄러와 비슷하나 스케줄러 풀 크기가 시스템의 가용 코어 수로 고정됨.
    * 상대적으로 빠르게 계산되고 메인 쓸레드에서 완료해야 할 경우 적합
  * Schedulers.from() (Executors Scheduler)
    * java.util.concurrent 패키지의 Executors 클래스로 생성된 커스텀 풀을 사용하기 위한 스케줄러
    * 옵저버블을 많이 만들 수 있는 경우 IO 스케줄러를 대체하여 제한된 워커 풀을 만드는데 사용
      ```
        final ExecutorService executor = Executors.newFixedThreadPool(10);
        final Scheduler pooledScheduler = Schedulers.from(executor);
      ```
  * Schedulers.immediate()
    * 현재 쓰레드에서 즉시 작업을 수행하는 스케줄러인데, rx v2에서는 없어짐. <br>(이유는 아래와 같음. trampoline을 대신 사용하라고 함)
    ```
    The immediate scheduler is not present in 2.x. It was frequently misused and didn't implement the Scheduler specification correctly anyway; it contained blocking sleep for delayed action and didn't support recursive scheduling at all. Use Schedulers.trampoline()instead.
    ```
* Scheduler 사용
  * subscribeOn() 을 통해 흐름이(Observable) 수행될 쓰레드를 지정할 수 있음.<br>
    참고 : blockingSubscribe는 항상 메인 쓰레드에서 수행됨.
    ```java
        Observable.just("a", "b", "c")
                .subscribeOn(Schedulers.io())
                .doOnNext(i -> System.out.println("doOnNext : " + i + ", " + Thread.currentThread().getName()))
                .subscribeOn(Schedulers.newThread())
                .doOnNext(i -> System.out.println("doOnNext : " + i + ", " + Thread.currentThread().getName()))
                .subscribeOn(Schedulers.single())
                .subscribe(i -> System.out.println("subscribe : " + i + ", " + Thread.currentThread().getName())); 

     doOnNext : a, RxCachedThreadScheduler-1
     doOnNext : a, RxCachedThreadScheduler-1
     subscribe : a, RxCachedThreadScheduler-1
     doOnNext : b, RxCachedThreadScheduler-1
     doOnNext : b, RxCachedThreadScheduler-1
     subscribe : b, RxCachedThreadScheduler-1
     doOnNext : c, RxCachedThreadScheduler-1
     doOnNext : c, RxCachedThreadScheduler-1
     subscribe : c, RxCachedThreadScheduler-1  
    ```
  * observeOn() 을 통해 연산이 수행될 쓰레드를 지정할 수 있음. 
    * 안드로이드의 경우 백그라운드 쓰레드에서 작업을 수행하고 결과를 바탕으로 <br>
      구독을 수행하여 뷰를 컨트롤 할 때에는 메인 쓰레드로 돌아와서 작업함.
    ```
        Observable.just("a", "b", "c")
                .subscribeOn(Schedulers.io())
                .doOnNext(i -> System.out.println("doOnNext : " + i + ", " + Thread.currentThread().getName()))
                .observeOn(Schedulers.newThread())
                .doOnNext(i -> System.out.println("doOnNext : " + i + ", " + Thread.currentThread().getName()))
                .subscribe(i -> System.out.println("subscribe : " + i + ", " + Thread.currentThread().getName()));

     doOnNext : a, RxCachedThreadScheduler-1
     doOnNext : b, RxCachedThreadScheduler-1
     doOnNext : c, RxCachedThreadScheduler-1
     doOnNext : a, RxNewThreadScheduler-1
     subscribe : a, RxNewThreadScheduler-1
     doOnNext : b, RxNewThreadScheduler-1
     subscribe : b, RxNewThreadScheduler-1
     doOnNext : c, RxNewThreadScheduler-1
     subscribe : c, RxNewThreadScheduler-1
    ```
  * Tip
    * 옵저버블의 흐름에 가능한 한 앞쪽에 .subscribeOn()을 배치해서 어떤 스케줄러가 구독을 시작하는지 확인하기 쉽게 하자.
    * .subscribe() 바로 앞에 .observeOn()을 배치하여 어느 스케줄러에서 실행되는지 확인하기 쉽게 하자.


* 병렬 처리
  * Observable 기준
    * 궁금증 : subscribe는 왜 Single Thread로만 되는 것인가? multiple thread 에 의한 subscribe가 왜 안되지? 
    ```java
        Observable.range(1, 100)
                .flatMap(i -> Observable.just(i)
                            .subscribeOn(Schedulers.io())
                            .map(in -> {
                                System.out.println(in + ", " + Thread.currentThread().getName());
                                return in;
                            }))
                .map(Object::toString)
                .observeOn(Schedulers.io())
                .subscribe(e -> System.out.println("subscribe : " + e + ", " + Thread.currentThread().getName()));

     3, RxCachedThreadScheduler-3
     8, RxCachedThreadScheduler-8
     7, RxCachedThreadScheduler-7
     6, RxCachedThreadScheduler-6
     5, RxCachedThreadScheduler-5
     4, RxCachedThreadScheduler-4
     1, RxCachedThreadScheduler-1
     2, RxCachedThreadScheduler-2
     10, RxCachedThreadScheduler-10
     9, RxCachedThreadScheduler-9
     12, RxCachedThreadScheduler-8
     13, RxCachedThreadScheduler-7
     14, RxCachedThreadScheduler-6
     15, RxCachedThreadScheduler-5
     11, RxCachedThreadScheduler-12
     subscribe : 3, RxCachedThreadScheduler-11
     22, RxCachedThreadScheduler-8
     20, RxCachedThreadScheduler-10
     25, RxCachedThreadScheduler-12
     21, RxCachedThreadScheduler-9
     19, RxCachedThreadScheduler-3
     18, RxCachedThreadScheduler-2
     17, RxCachedThreadScheduler-1
     16, RxCachedThreadScheduler-4
     30, RxCachedThreadScheduler-12
     32, RxCachedThreadScheduler-3
     29, RxCachedThreadScheduler-10
     27, RxCachedThreadScheduler-8
     26, RxCachedThreadScheduler-5
     24, RxCachedThreadScheduler-6
     40, RxCachedThreadScheduler-5
     23, RxCachedThreadScheduler-7
     subscribe : 5, RxCachedThreadScheduler-11
     subscribe : 6, RxCachedThreadScheduler-11
     39, RxCachedThreadScheduler-8
     43, RxCachedThreadScheduler-5
     38, RxCachedThreadScheduler-10
     41, RxCachedThreadScheduler-14
     37, RxCachedThreadScheduler-3
     36, RxCachedThreadScheduler-12
     35, RxCachedThreadScheduler-4
     48, RxCachedThreadScheduler-10
     34, RxCachedThreadScheduler-1
     33, RxCachedThreadScheduler-2
     51, RxCachedThreadScheduler-12
     28, RxCachedThreadScheduler-13
     31, RxCachedThreadScheduler-9
     56, RxCachedThreadScheduler-12
     55, RxCachedThreadScheduler-2
     54, RxCachedThreadScheduler-1
     53, RxCachedThreadScheduler-10
     52, RxCachedThreadScheduler-4
     50, RxCachedThreadScheduler-3
     59, RxCachedThreadScheduler-9
     60, RxCachedThreadScheduler-12
     45, RxCachedThreadScheduler-15
     49, RxCachedThreadScheduler-14
     63, RxCachedThreadScheduler-10
     64, RxCachedThreadScheduler-4
     47, RxCachedThreadScheduler-5
     68, RxCachedThreadScheduler-15
     69, RxCachedThreadScheduler-14
     46, RxCachedThreadScheduler-8
     44, RxCachedThreadScheduler-7
     74, RxCachedThreadScheduler-14
     subscribe : 7, RxCachedThreadScheduler-11
     42, RxCachedThreadScheduler-6
     subscribe : 8, RxCachedThreadScheduler-11
     75, RxCachedThreadScheduler-8
     76, RxCachedThreadScheduler-7
     73, RxCachedThreadScheduler-15
     71, RxCachedThreadScheduler-4
     72, RxCachedThreadScheduler-5
     77, RxCachedThreadScheduler-17
     70, RxCachedThreadScheduler-10
     67, RxCachedThreadScheduler-12
     66, RxCachedThreadScheduler-9
     65, RxCachedThreadScheduler-3
     62, RxCachedThreadScheduler-1
     61, RxCachedThreadScheduler-2
     58, RxCachedThreadScheduler-16
     57, RxCachedThreadScheduler-13
     90, RxCachedThreadScheduler-1
     89, RxCachedThreadScheduler-3
     88, RxCachedThreadScheduler-9
     87, RxCachedThreadScheduler-12
     86, RxCachedThreadScheduler-10
     85, RxCachedThreadScheduler-17
     84, RxCachedThreadScheduler-5
     83, RxCachedThreadScheduler-4
     82, RxCachedThreadScheduler-15
     98, RxCachedThreadScheduler-12
     99, RxCachedThreadScheduler-10
     100, RxCachedThreadScheduler-17
     81, RxCachedThreadScheduler-7
     80, RxCachedThreadScheduler-8
     79, RxCachedThreadScheduler-6
     78, RxCachedThreadScheduler-14
     subscribe : 4, RxCachedThreadScheduler-11
     subscribe : 1, RxCachedThreadScheduler-11
     subscribe : 2, RxCachedThreadScheduler-11
     subscribe : 10, RxCachedThreadScheduler-11
     subscribe : 9, RxCachedThreadScheduler-11
     subscribe : 12, RxCachedThreadScheduler-11
     97, RxCachedThreadScheduler-9
     96, RxCachedThreadScheduler-3
     95, RxCachedThreadScheduler-1
     91, RxCachedThreadScheduler-18
     94, RxCachedThreadScheduler-13
     93, RxCachedThreadScheduler-16
     92, RxCachedThreadScheduler-2
     subscribe : 13, RxCachedThreadScheduler-11
     subscribe : 14, RxCachedThreadScheduler-11
     subscribe : 15, RxCachedThreadScheduler-11
     subscribe : 11, RxCachedThreadScheduler-11
     subscribe : 22, RxCachedThreadScheduler-11
     subscribe : 20, RxCachedThreadScheduler-11
     subscribe : 25, RxCachedThreadScheduler-11
     subscribe : 21, RxCachedThreadScheduler-11
     subscribe : 19, RxCachedThreadScheduler-11
     subscribe : 18, RxCachedThreadScheduler-11
     subscribe : 17, RxCachedThreadScheduler-11
     subscribe : 16, RxCachedThreadScheduler-11
     subscribe : 30, RxCachedThreadScheduler-11
     subscribe : 32, RxCachedThreadScheduler-11
     subscribe : 29, RxCachedThreadScheduler-11
     subscribe : 27, RxCachedThreadScheduler-11
     subscribe : 26, RxCachedThreadScheduler-11
     subscribe : 24, RxCachedThreadScheduler-11
     subscribe : 40, RxCachedThreadScheduler-11
     subscribe : 23, RxCachedThreadScheduler-11
     subscribe : 39, RxCachedThreadScheduler-11
     subscribe : 43, RxCachedThreadScheduler-11
     subscribe : 38, RxCachedThreadScheduler-11
     subscribe : 41, RxCachedThreadScheduler-11
     subscribe : 37, RxCachedThreadScheduler-11
     subscribe : 36, RxCachedThreadScheduler-11
     subscribe : 35, RxCachedThreadScheduler-11
     subscribe : 48, RxCachedThreadScheduler-11
     subscribe : 34, RxCachedThreadScheduler-11
     subscribe : 33, RxCachedThreadScheduler-11
     subscribe : 51, RxCachedThreadScheduler-11
     subscribe : 28, RxCachedThreadScheduler-11
     subscribe : 31, RxCachedThreadScheduler-11
     subscribe : 56, RxCachedThreadScheduler-11
     subscribe : 55, RxCachedThreadScheduler-11
     subscribe : 54, RxCachedThreadScheduler-11
     subscribe : 53, RxCachedThreadScheduler-11
     subscribe : 52, RxCachedThreadScheduler-11
     subscribe : 50, RxCachedThreadScheduler-11
     subscribe : 59, RxCachedThreadScheduler-11
     subscribe : 60, RxCachedThreadScheduler-11
     subscribe : 45, RxCachedThreadScheduler-11
     subscribe : 49, RxCachedThreadScheduler-11
     subscribe : 63, RxCachedThreadScheduler-11
     subscribe : 64, RxCachedThreadScheduler-11
     subscribe : 47, RxCachedThreadScheduler-11
     subscribe : 68, RxCachedThreadScheduler-11
     subscribe : 69, RxCachedThreadScheduler-11
     subscribe : 46, RxCachedThreadScheduler-11
     subscribe : 44, RxCachedThreadScheduler-11
     subscribe : 74, RxCachedThreadScheduler-11
     subscribe : 42, RxCachedThreadScheduler-11
     subscribe : 75, RxCachedThreadScheduler-11
     subscribe : 76, RxCachedThreadScheduler-11
     subscribe : 73, RxCachedThreadScheduler-11
     subscribe : 71, RxCachedThreadScheduler-11
     subscribe : 72, RxCachedThreadScheduler-11
     subscribe : 77, RxCachedThreadScheduler-11
     subscribe : 70, RxCachedThreadScheduler-11
     subscribe : 67, RxCachedThreadScheduler-11
     subscribe : 66, RxCachedThreadScheduler-11
     subscribe : 65, RxCachedThreadScheduler-11
     subscribe : 62, RxCachedThreadScheduler-11
     subscribe : 61, RxCachedThreadScheduler-11
     subscribe : 58, RxCachedThreadScheduler-11
     subscribe : 57, RxCachedThreadScheduler-11
     subscribe : 90, RxCachedThreadScheduler-11
     subscribe : 89, RxCachedThreadScheduler-11
     subscribe : 88, RxCachedThreadScheduler-11
     subscribe : 87, RxCachedThreadScheduler-11
     subscribe : 86, RxCachedThreadScheduler-11
     subscribe : 85, RxCachedThreadScheduler-11
     subscribe : 84, RxCachedThreadScheduler-11
     subscribe : 83, RxCachedThreadScheduler-11
     subscribe : 82, RxCachedThreadScheduler-11
     subscribe : 98, RxCachedThreadScheduler-11
     subscribe : 99, RxCachedThreadScheduler-11
     subscribe : 100, RxCachedThreadScheduler-11
     subscribe : 81, RxCachedThreadScheduler-11
     subscribe : 80, RxCachedThreadScheduler-11
     subscribe : 79, RxCachedThreadScheduler-11
     subscribe : 78, RxCachedThreadScheduler-11
     subscribe : 97, RxCachedThreadScheduler-11
     subscribe : 96, RxCachedThreadScheduler-11
     subscribe : 95, RxCachedThreadScheduler-11
     subscribe : 91, RxCachedThreadScheduler-11
     subscribe : 94, RxCachedThreadScheduler-11
     subscribe : 93, RxCachedThreadScheduler-11
     subscribe : 92, RxCachedThreadScheduler-11
    ```
  * Flowable 기준
    ```java
        Flowable.range(1, 100)
                .parallel(50)
                .runOn(Schedulers.io())
                .flatMap(i -> Flowable.just(i)
                        .subscribeOn(Schedulers.io())
                        .map(in -> {
                            System.out.println(in + ", " + Thread.currentThread().getName());
                            return in;
                        }))
                .sequential()
                .subscribe(e -> System.out.println("subscribe : " + e + ", " + Thread.currentThread().getName()));

     7, RxCachedThreadScheduler-9
     14, RxCachedThreadScheduler-15
     subscribe : 7, RxCachedThreadScheduler-9
     33, RxCachedThreadScheduler-34
     11, RxCachedThreadScheduler-12
     36, RxCachedThreadScheduler-37
     10, RxCachedThreadScheduler-11
     26, RxCachedThreadScheduler-27
     18, RxCachedThreadScheduler-21
     29, RxCachedThreadScheduler-30
     22, RxCachedThreadScheduler-23
     42, RxCachedThreadScheduler-43
     27, RxCachedThreadScheduler-28
     43, RxCachedThreadScheduler-44
     41, RxCachedThreadScheduler-42
     46, RxCachedThreadScheduler-49
     47, RxCachedThreadScheduler-50
     40, RxCachedThreadScheduler-41
     48, RxCachedThreadScheduler-48
     39, RxCachedThreadScheduler-40
     38, RxCachedThreadScheduler-39
     55, RxCachedThreadScheduler-11
     37, RxCachedThreadScheduler-38
     35, RxCachedThreadScheduler-36
     subscribe : 14, RxCachedThreadScheduler-9
     59, RxCachedThreadScheduler-43
     60, RxCachedThreadScheduler-21
     21, RxCachedThreadScheduler-19
     16, RxCachedThreadScheduler-18
     34, RxCachedThreadScheduler-35
     65, RxCachedThreadScheduler-50
     66, RxCachedThreadScheduler-41
     24, RxCachedThreadScheduler-24
     23, RxCachedThreadScheduler-25
     1, RxCachedThreadScheduler-1
     25, RxCachedThreadScheduler-26
     73, RxCachedThreadScheduler-43
     5, RxCachedThreadScheduler-7
     13, RxCachedThreadScheduler-14
     77, RxCachedThreadScheduler-35
     78, RxCachedThreadScheduler-50
     9, RxCachedThreadScheduler-10
     4, RxCachedThreadScheduler-6
     17, RxCachedThreadScheduler-20
     32, RxCachedThreadScheduler-33
     84, RxCachedThreadScheduler-43
     2, RxCachedThreadScheduler-2
     3, RxCachedThreadScheduler-5
     20, RxCachedThreadScheduler-17
     12, RxCachedThreadScheduler-13
     6, RxCachedThreadScheduler-8
     15, RxCachedThreadScheduler-16
     92, RxCachedThreadScheduler-33
     93, RxCachedThreadScheduler-43
     95, RxCachedThreadScheduler-5
     19, RxCachedThreadScheduler-22
     30, RxCachedThreadScheduler-31
     8, RxCachedThreadScheduler-4
     31, RxCachedThreadScheduler-32
     28, RxCachedThreadScheduler-29
     53, RxCachedThreadScheduler-43
     100, RxCachedThreadScheduler-33
     98, RxCachedThreadScheduler-8
     99, RxCachedThreadScheduler-16
     97, RxCachedThreadScheduler-13
     96, RxCachedThreadScheduler-17
     94, RxCachedThreadScheduler-2
     91, RxCachedThreadScheduler-20
     90, RxCachedThreadScheduler-6
     89, RxCachedThreadScheduler-10
     88, RxCachedThreadScheduler-50
     87, RxCachedThreadScheduler-35
     85, RxCachedThreadScheduler-7
     86, RxCachedThreadScheduler-14
     83, RxCachedThreadScheduler-26
     82, RxCachedThreadScheduler-1
     81, RxCachedThreadScheduler-25
     79, RxCachedThreadScheduler-41
     80, RxCachedThreadScheduler-24
     76, RxCachedThreadScheduler-18
     75, RxCachedThreadScheduler-19
     74, RxCachedThreadScheduler-21
     71, RxCachedThreadScheduler-38
     72, RxCachedThreadScheduler-36
     70, RxCachedThreadScheduler-11
     69, RxCachedThreadScheduler-39
     67, RxCachedThreadScheduler-48
     68, RxCachedThreadScheduler-40
     64, RxCachedThreadScheduler-49
     63, RxCachedThreadScheduler-42
     62, RxCachedThreadScheduler-44
     61, RxCachedThreadScheduler-28
     subscribe : 18, RxCachedThreadScheduler-9
     58, RxCachedThreadScheduler-23
     subscribe : 19, RxCachedThreadScheduler-9
     subscribe : 20, RxCachedThreadScheduler-9
     57, RxCachedThreadScheduler-30
     56, RxCachedThreadScheduler-27
     54, RxCachedThreadScheduler-37
     52, RxCachedThreadScheduler-12
     51, RxCachedThreadScheduler-34
     50, RxCachedThreadScheduler-15
     49, RxCachedThreadScheduler-47
     45, RxCachedThreadScheduler-46
     44, RxCachedThreadScheduler-45
     subscribe : 21, RxCachedThreadScheduler-9
     subscribe : 22, RxCachedThreadScheduler-9
     subscribe : 23, RxCachedThreadScheduler-9
     subscribe : 24, RxCachedThreadScheduler-9
     subscribe : 25, RxCachedThreadScheduler-9
     subscribe : 26, RxCachedThreadScheduler-9
     subscribe : 27, RxCachedThreadScheduler-9
     subscribe : 28, RxCachedThreadScheduler-9
     subscribe : 29, RxCachedThreadScheduler-9
     subscribe : 30, RxCachedThreadScheduler-9
     subscribe : 31, RxCachedThreadScheduler-9
     subscribe : 32, RxCachedThreadScheduler-9
     subscribe : 33, RxCachedThreadScheduler-9
     subscribe : 34, RxCachedThreadScheduler-9
     subscribe : 35, RxCachedThreadScheduler-9
     subscribe : 3, RxCachedThreadScheduler-9
     subscribe : 1, RxCachedThreadScheduler-9
     subscribe : 2, RxCachedThreadScheduler-9
     subscribe : 4, RxCachedThreadScheduler-9
     subscribe : 5, RxCachedThreadScheduler-9
     subscribe : 6, RxCachedThreadScheduler-9
     subscribe : 8, RxCachedThreadScheduler-9
     subscribe : 9, RxCachedThreadScheduler-9
     subscribe : 10, RxCachedThreadScheduler-9
     subscribe : 11, RxCachedThreadScheduler-9
     subscribe : 12, RxCachedThreadScheduler-9
     subscribe : 13, RxCachedThreadScheduler-9
     subscribe : 15, RxCachedThreadScheduler-9
     subscribe : 16, RxCachedThreadScheduler-9
     subscribe : 17, RxCachedThreadScheduler-9
     subscribe : 36, RxCachedThreadScheduler-9
     subscribe : 37, RxCachedThreadScheduler-9
     subscribe : 38, RxCachedThreadScheduler-9
     subscribe : 39, RxCachedThreadScheduler-9
     subscribe : 40, RxCachedThreadScheduler-9
     subscribe : 41, RxCachedThreadScheduler-9
     subscribe : 42, RxCachedThreadScheduler-9
     subscribe : 43, RxCachedThreadScheduler-9
     subscribe : 44, RxCachedThreadScheduler-9
     subscribe : 45, RxCachedThreadScheduler-9
     subscribe : 46, RxCachedThreadScheduler-9
     subscribe : 47, RxCachedThreadScheduler-9
     subscribe : 48, RxCachedThreadScheduler-9
     subscribe : 49, RxCachedThreadScheduler-9
     subscribe : 50, RxCachedThreadScheduler-9
     subscribe : 51, RxCachedThreadScheduler-9
     subscribe : 52, RxCachedThreadScheduler-9
     subscribe : 54, RxCachedThreadScheduler-9
     subscribe : 55, RxCachedThreadScheduler-9
     subscribe : 56, RxCachedThreadScheduler-9
     subscribe : 57, RxCachedThreadScheduler-9
     subscribe : 58, RxCachedThreadScheduler-9
     subscribe : 59, RxCachedThreadScheduler-9
     subscribe : 60, RxCachedThreadScheduler-9
     subscribe : 61, RxCachedThreadScheduler-9
     subscribe : 62, RxCachedThreadScheduler-9
     subscribe : 63, RxCachedThreadScheduler-9
     subscribe : 64, RxCachedThreadScheduler-9
     subscribe : 65, RxCachedThreadScheduler-9
     subscribe : 66, RxCachedThreadScheduler-9
     subscribe : 67, RxCachedThreadScheduler-9
     subscribe : 68, RxCachedThreadScheduler-9
     subscribe : 69, RxCachedThreadScheduler-9
     subscribe : 70, RxCachedThreadScheduler-9
     subscribe : 71, RxCachedThreadScheduler-9
     subscribe : 72, RxCachedThreadScheduler-9
     subscribe : 73, RxCachedThreadScheduler-9
     subscribe : 74, RxCachedThreadScheduler-9
     subscribe : 75, RxCachedThreadScheduler-9
     subscribe : 76, RxCachedThreadScheduler-9
     subscribe : 77, RxCachedThreadScheduler-9
     subscribe : 78, RxCachedThreadScheduler-9
     subscribe : 79, RxCachedThreadScheduler-9
     subscribe : 80, RxCachedThreadScheduler-9
     subscribe : 81, RxCachedThreadScheduler-9
     subscribe : 82, RxCachedThreadScheduler-9
     subscribe : 83, RxCachedThreadScheduler-9
     subscribe : 84, RxCachedThreadScheduler-9
     subscribe : 85, RxCachedThreadScheduler-9
     subscribe : 86, RxCachedThreadScheduler-9
     subscribe : 87, RxCachedThreadScheduler-9
     subscribe : 88, RxCachedThreadScheduler-9
     subscribe : 89, RxCachedThreadScheduler-9
     subscribe : 90, RxCachedThreadScheduler-9
     subscribe : 91, RxCachedThreadScheduler-9
     subscribe : 92, RxCachedThreadScheduler-9
     subscribe : 93, RxCachedThreadScheduler-9
     subscribe : 94, RxCachedThreadScheduler-9
     subscribe : 95, RxCachedThreadScheduler-9
     subscribe : 96, RxCachedThreadScheduler-9
     subscribe : 97, RxCachedThreadScheduler-9
     subscribe : 98, RxCachedThreadScheduler-9
     subscribe : 99, RxCachedThreadScheduler-9
     subscribe : 100, RxCachedThreadScheduler-9
     subscribe : 53, RxCachedThreadScheduler-9
    ```