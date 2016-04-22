Welcome to the YLUtilityDemos wiki!
# YLUtilityDemos
**这个repo主要是测试所需要用到的方法和一些demo.主要是方便找demo的同学,和想知道一些方法是怎么使用的,一个方法或者一个Demo必须具有隔离性,尽量不用到第三方库,保证demo的纯洁性.方便学习也方便自己使用扩展.**

##原则:

      ① 方法的demo体量较小的话就尽量不要创建新的文件了,直接写在YLViewController.h暴露一个方法,相当于一个开关,写完之后可以在   
         YLViewController.m的viewDidLoad方法中调用.结构保持非常清晰.  
      ②
 
###方法1:boundingRectWithSize Demo 1.算出来了具有属性的文字所占有的空间 2.ParagraphStyle属性,例如字体行间距,首行缩进

###方法2:简单使用NSDictionary和NSMutableDictionary, 包括初始化,遍历,删除,修改等,建议  
单步或者断点调试着看