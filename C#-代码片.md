
***
###  方法名与类名的获取<br>
建议，先引入命名空间，减少代码量<br>
using System.Reflection.MethodBase;<br>
> 获取C#类中类名：System.Reflection.MethodBase.GetCurrentMethod().DeclaringType.Name;<br>
> 获取C#类中类名（包含命名空间）：System.Reflection.MethodBase.GetCurrentMethod().DeclaringType.FullName;<br>
> 获取C# 类中方法名：System.Reflection.MethodBase.GetCurrentMethod().Name;<br>
> 

***
