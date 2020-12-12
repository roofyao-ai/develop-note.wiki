
###  方法名与类名的获取<br>
建议，先引入命名空间，减少代码量<br>
using System.Reflection;<br>
获取C#类中类名：System.Reflection.MethodBase.GetCurrentMethod().DeclaringType.Name;<br>
获取C#类中类名（包含命名空间）：System.Reflection.MethodBase.GetCurrentMethod().DeclaringType.FullName;<br>
获取C# 类中方法名：System.Reflection.MethodBase.GetCurrentMethod().Name;<br>
***
### 快捷的打印Log<br>
使用前需要using如下：<br>
```c#
using UnityEngine;<br>
using System.Reflection;<br>
Debug.LogFormat("{0} {1}", MethodBase.GetCurrentMethod().DeclaringType.Name, MethodBase.GetCurrentMethod().Name);
```
***
