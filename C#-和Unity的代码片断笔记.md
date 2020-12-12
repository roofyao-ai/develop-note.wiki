
###  方法名与类名的获取<br>
建议，先引入命名空间，减少代码量<br>
```c# 
using System.Reflection;
```
获取C#类中类名：
```c#
System.Reflection.MethodBase.GetCurrentMethod().DeclaringType.Name;
```
获取C#类中类名（包含命名空间）：
```c#
System.Reflection.MethodBase.GetCurrentMethod().DeclaringType.FullName;
```
获取C# 类中方法名：
```c#
System.Reflection.MethodBase.GetCurrentMethod().Name;
```
***
### 快捷的打印Log<br>
使用前需要using如下：<br>
```c#
using UnityEngine;
using System.Reflection;
Debug.LogFormat("{0} {1}", MethodBase.GetCurrentMethod().DeclaringType.Name, MethodBase.GetCurrentMethod().Name);
```
***
