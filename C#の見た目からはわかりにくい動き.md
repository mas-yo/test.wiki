Welcome to the test wiki!
# 値型と参照型

```C#
public class Program
{
	public class Hoge1
	{
	}
	
	public struct Hoge2
	{
	}
	
	public static void Func(Hoge1 h1, Hoge2 h2)
	{
	}
	public static void Main()
	{
		var hoge1 = new Hoge1();    //こっちはヒープ
		var hoge2 = new Hoge2();    //こっちはスタック
		
		Func(hoge1,    //こっちは参照渡し
			 hoge2);   //こっちはコピー
	}
}
```


| 特徴              | 値型 (Value Type)                          | 参照型 (Reference Type)                 |
|-------------------|--------------------------------------------|-----------------------------------------|
| メモリの配置       | スタック                                   | ヒープ                                  |
| コピー             | 値がコピーされる                            | 参照がコピーされる                      |
| 割り当て方法       | 直接メモリに格納                             | ヒープに格納され、スタックに参照が格納される |
| パフォーマンス     | 高速                                        | ヒープのため若干遅い                    |
| 使用例             | 基本データ型（int, float, bool, structなど）  | クラス、配列、デリゲート、文字列など      |
| メモリ管理         | スコープを外れると自動的に解放                | ガベージコレクタによって管理される       |




# ボックス化

```C#
public class Program
{
    //何でも受け取れる関数
	public static void Func(object obj)
	{
	}
	public static void Main()
	{
		int a = 1;
		Func(a);     //勝手に参照型になる
	}
}
```


# ガベージコレクタ

```C#
public class Program
{
	public class Hoge
	{
	}
	public static void Func()
	{
		var a = new Hoge();    //ここでヒープに確保されたメモリは、この関数を抜けたあとGCにより開放される
	}
	public static void Main()
	{
		Func();
	}
}
```

# yield return

```C#
using System;
using System.Collections.Generic;

public class Program
{
    public static void Main()
    {
        foreach (var value in GetNumbers())
        {
            Console.WriteLine(value);
        }
    }

    public static IEnumerable<int> GetNumbers()
    {
        yield return 1;
        yield return 2;
        yield return 3;
    }
}

```

↓

```C#
using System;
using System.Collections;
using System.Collections.Generic;

public class Program
{
    public static void Main()
    {
        foreach (var value in GetNumbers())
        {
            Console.WriteLine(value);
        }
    }

    public static IEnumerable<int> GetNumbers()
    {
        return new NumberEnumerable();
    }

    private class NumberEnumerable : IEnumerable<int>, IEnumerator<int>
    {
        private int currentState = -1;

        public int Current
        {
            get
            {
                switch (currentState)
                {
                    case 0: return 1;
                    case 1: return 2;
                    case 2: return 3;
                    default: throw new InvalidOperationException();
                }
            }
        }

        object IEnumerator.Current => Current;

        public bool MoveNext()
        {
            currentState++;
            return currentState < 3;
        }

        public void Reset()
        {
            currentState = -1;
        }

        public void Dispose()
        {
            // 必要に応じてリソースを解放
        }

        public IEnumerator<int> GetEnumerator()
        {
            return this;
        }

        IEnumerator IEnumerable.GetEnumerator()
        {
            return GetEnumerator();
        }
    }
}

```




# async/await

```C#
public async Task<int> GetDataAsync()
{
    await Task.Delay(1000); // Simulate an async operation
    return 42;
}
```

```C#
public Task<int> GetDataAsync()
{
    var stateMachine = new GetDataAsyncStateMachine();
    stateMachine.builder = AsyncTaskMethodBuilder<int>.Create();
    stateMachine.state = -1;
    stateMachine.builder.Start(ref stateMachine);
    return stateMachine.builder.Task;
}

private struct GetDataAsyncStateMachine : IAsyncStateMachine
{
    public int state;
    public AsyncTaskMethodBuilder<int> builder;
    private TaskAwaiter awaiter;

    public void MoveNext()
    {
        int result;
        try
        {
            if (state == -1)
            {
                awaiter = Task.Delay(1000).GetAwaiter();
                if (!awaiter.IsCompleted)
                {
                    state = 0;
                    builder.AwaitUnsafeOnCompleted(ref awaiter, ref this);
                    return;
                }
            }
            else if (state == 0)
            {
                awaiter.GetResult();
            }

            result = 42;
        }
        catch (Exception ex)
        {
            builder.SetException(ex);
            return;
        }

        builder.SetResult(result);
    }

    public void SetStateMachine(IAsyncStateMachine stateMachine)
    {
        builder.SetStateMachine(stateMachine);
    }
}

```
# 仮想関数呼び出し

```C#
using System;

public class BaseClass
{
    public virtual void Display()
    {
        Console.WriteLine("BaseClass Display");
    }
}

public class DerivedClass : BaseClass
{
    public override void Display()
    {
        Console.WriteLine("DerivedClass Display");
    }
}

public class Program
{
    public static void Main()
    {
        BaseClass obj = new DerivedClass();
        obj.Display();  // "DerivedClass Display" が出力される
    }
}
```


実行時の仕組み
C#では、仮想関数の呼び出しは「仮想関数テーブル（Virtual Method Table, VMT）」または「仮想テーブル（vtable）」と呼ばれる仕組みを使って実現されます。以下はその仕組みの概要です：

仮想テーブル（vtable）:

各クラスには仮想テーブルがあり、そのクラスの仮想メソッドのアドレスが含まれています。
クラスが仮想メソッドを持っている場合、オブジェクトには仮想テーブルへのポインタ（vptr）が含まれます。
メソッド呼び出しの流れ:

基底クラスの仮想メソッドをオーバーライドした派生クラスのオブジェクトが作成されると、そのオブジェクトのvptrは派生クラスの仮想テーブルを指します。
仮想メソッドが呼び出されると、実行時にそのオブジェクトのvptrを介して正しい仮想テーブルを参照し、適切なメソッドが呼び出されます。


# ラムダ式

```C#
using System;
using System.Collections.Generic;
					
public class Program
{
	public interface FunctionObject
	{
		public int Invoke(int a);
	}
	public class Func1 : FunctionObject
	{
		public int Invoke(int a)
		{
			return a * 2;
		}
	}
	public class Func2 : FunctionObject
	{
		private int capturedValue;
		public Func2(int capture)
		{
			this.capturedValue = capture;
		}
		public int Invoke(int a)
		{
			return a * capturedValue;
		}
	}
	public static void ApplyFunc2(List<int> list, FunctionObject func)
	{
		for (int i = 0;i < list.Count; i++)
		{
			list[i] = func.Invoke(list[i]);
		}
	}
	
	public static void ApplyFunc(List<int> list, Func<int, int> func)
	{
		for (int i = 0;i < list.Count; i++)
		{
			list[i] = func(list[i]);
		}
	}
	
	public static void Main()
	{
		var list = new List<int>() { 1, 2, 3 };
		
		ApplyFunc(list, x => x * 2);

		int outerValue = 3;
		ApplyFunc(list, x => x * outerValue);
		
		foreach (var i in list)
		{
			Console.WriteLine(i);
		}
	}
}
```

```C#
using System;
using System.Collections.Generic;
					
public class Program
{
	public interface FunctionObject
	{
		public int Invoke(int a);
	}
	public class Func1 : FunctionObject
	{
		public int Invoke(int a)
		{
			return a * 2;
		}
	}
	public class Func2 : FunctionObject
	{
		private int capturedValue;
		public Func2(int capture)
		{
			this.capturedValue = capture;
		}
		public int Invoke(int a)
		{
			return a * capturedValue;
		}
	}
	public static void ApplyFunc(List<int> list, FunctionObject func)
	{
		for (int i = 0;i < list.Count; i++)
		{
			list[i] = func.Invoke(list[i]);
		}
	}
	public static void Main()
	{
		var list = new List<int>() { 1, 2, 3 };
		
		ApplyFunc(list, new Func2(3));
		
		foreach (var i in list)
		{
			Console.WriteLine(i);
		}
	}
}
```