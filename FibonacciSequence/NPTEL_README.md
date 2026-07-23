## Introduction
Hello I am Sudheer, Today I will be writing some Algo Steps.
**I easily forget the steps**

### 1. Fibonaci Sequence

1. main logic
  1. while(i < n)
      [
        print(f0);
        next = f0 + f1;
        f0 = f1;
        f1 = next;
      ]

2. Recusive Logic
  1. Fibo(n)
      [
        if(n == 0) return 0;
        if(n == 1) return 1;
        return Fibo(n - 1) + Fibo(n - 2);
      ]
  2. __Keypoint__ that you always forget for recursive logic
        we call the function using a loop!