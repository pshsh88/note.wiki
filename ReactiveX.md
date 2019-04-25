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
    * Observable로 parallel 을 하려면 내부에서 Observable로 Wrapping해서 flatMap으로 흐름을 쪼개서 처리해야 함.
    * 궁금증 : subscribe는 왜 Single Thread로만 되는 것인가? multiple thread 에 의한 subscribe가 왜 안되지? 
    ```java
        Observable.range(1, 100)
                .flatMap(i -> Observable.just(i)
                            .subscribeOn(Schedulers.io())
                            .map(in -> {
                                System.out.println(in + ", " + Thread.currentThread().getName());
                                return in;
                            }))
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
        ... 중략 ...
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
       ... 이하 생략 (11 쓰레드로만 동작)
    ```
  * Flowable 기준
    * Observable과 유사한 방법으로 구현한 경우
    ```java
        Flowable.range(1, 100)
                .flatMap(i -> Flowable.just(i)
                        .subscribeOn(Schedulers.io())
                        .map(in -> {
                            System.out.println(in + ", " + Thread.currentThread().getName());
                            return in;
                        }))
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
      ... 중략 ...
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
      ... 이하 생략
    ```
    * parallel을 사용했지만 sequential로 흐름을 하나로 합친 경우
    ```
        Flowable.range(1, 100)
                .parallel(50) // 50개의 레일을 통해 처리
                .runOn(Schedulers.io()) // io Scheduler 쓰레드풀에서 작업 수행
                .flatMap(i -> Flowable.just(i)
                        .subscribeOn(Schedulers.io())
                        .map(in -> {
                            System.out.println(in + ", " + Thread.currentThread().getName());
                            return in;
                        }))
                .sequential() // sequential은 흐름을 하나로 합치기 때문에 subscribe가 하나의 Thread에서 처리 됨.
                .subscribe(e -> System.out.println("subscribe : " + e + ", " + Thread.currentThread().getName()));
    ```
    * parallel을 통한 간단한 병렬 처리
    ```
        Flowable.range(1, 100)
                .parallel(50) // 50개의 레일을 통해 처리
                .runOn(Schedulers.io()) // io Scheduler 쓰레드풀에서 작업 수행
                .doOnNext(e -> System.out.println("doOnNext : " + e + ", " + Thread.currentThread().getName()))
                .sequential()
                .subscribe();
    ```

* 아직 확인이 필요한 부분
  * ParallelFlowable에서 Subscriber를 구현하여 사용하는 방법
    * 레일 수 (parallelism)와 Subscriber의 수가 같아야 함. (왜?)
    ```
        Flowable.range(1, 10).parallel(2).runOn(Schedulers.io()).subscribe(new Subscriber[]{new Subscriber<Integer>() {

            @Override
            public void onSubscribe(Subscription s) {
                System.out.println("OnSubscribe start" + ", " + Thread.currentThread().getName());
                s.request(Long.MAX_VALUE);
                System.out.println("OnSubscribe end" + ", " + Thread.currentThread().getName());
            }

            @Override
            public void onNext(Integer v) {
                System.out.println(v + ", " + Thread.currentThread().getName());
            }

            @Override
            public void onError(Throwable e) {
                e.printStackTrace();
            }

            @Override
            public void onComplete() {
                System.out.println("Done" + ", " + Thread.currentThread().getName());
            }
        }, new Subscriber<Integer>() {

            @Override
            public void onSubscribe(Subscription s) {
                System.out.println("OnSubscribe start2" + ", " + Thread.currentThread().getName());
                s.request(Long.MAX_VALUE);
                System.out.println("OnSubscribe end2" + ", " + Thread.currentThread().getName());
            }

            @Override
            public void onNext(Integer v) {
                System.out.println(v + ", " + Thread.currentThread().getName());
            }

            @Override
            public void onError(Throwable e) {
                e.printStackTrace();
            }

            @Override
            public void onComplete() {
                System.out.println("Done" + ", " + Thread.currentThread().getName());
            }

    ```  