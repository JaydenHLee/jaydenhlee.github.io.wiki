From C++11, synchronization of multi thread is done by using mutex.

```
#include <iostream>
#include <vector>
#include <mutex>
#include <thread>
using namespace std;

mutex gMutex;
vector<int> gList;

void func()
{
  while(TRUE)
  {
     gMutex.lock();
     if(FALSE == gList.empty())
     {
         ...
     }
     gMutex.unlock();
  }
}

int main()
{
  for (auto i =0; i<100; ++i)
  {
    gList.push_back(i);
  }
  
  thread t1(func);
  thread t2(func);
  thread t3(func);
}
```

Unlock is not necessary with std:lock_guard<T>
It automatically performs unlock when it is destructed.

```
#include <iostream>
#include <vector>
#include <mutex>
#include <thread>
using namespace std;

recursive_mutex gMutex;
vector<int> gList;

void func()
{
  while(TRUE)
  {
     std::lock_guard<recursive_mutex> lg(gMutex);
     if(FALSE == gList.empty())
     {
         ...
     }
     //gMutex.unlock();
  }
}

int main()
{
  for (auto i =0; i<100; ++i)
  {
    gList.push_back(i);
  }
  
  thread t1(func);
  thread t2(func);
  thread t3(func);
}
```

  
     


