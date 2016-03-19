#Lab1 Documentation
##How To Use?
    see lab1 specification.doc
##Implementation
###What we change?
    // 这里总结一下主要有哪些改动
###Design Pattern
####Decorator Pattern
    BeverageWithIngredient是一个Decorator，Ginger, Milk, Jasmine, WhipCream, Chocolate 是继承自BeverageWithIngredient的concerete decorator。
    采用装饰者模式而不是简单的继承并为每一种饮料建一个类，有效的避免了类数量过多的问题，使得我们能够以动态的为饮料添加调味品，提高了整个系统的灵活性。通过添加不同的装饰器（也调味品）和装饰器之间的排列组合，可以创造出很多不同的组合，进而可以简单地得到很复杂的饮料。
####Strategy Pattern
    由于茶饮料和咖啡饮料计算金额的方式不同，便定义了一个公共接口 SizeFactor，并使TeaBased和CoffeeBased以不同的方式实现SizeFactor。
    “策略模式定义了一系列的算法，并将每一个算法封装起来，而且使它们还可以相互替换。策略模式让算法独立于使用它的客户而独立变化。”
    策略模式不仅保持了继承的代码重用的优点，还比继承更加灵活。由于算法之间相互独立，还非常易于扩展，如果有新的饮料品种，比如可乐，那么就可以容易的写一个ColaBased继承自Sizefactor，实现不同大小的可乐的金额计算。
####Factory Pattern
    用工厂模式生成订单。主要考虑是扩展多订单模式的时候只要简单调用一下单一订单的生成函数，这样比较方便。而且也让main函数更加简洁，目的性更明确。

##Conclusion
    // 这里写些感想
    我觉得单元测试是一个很方便的东西，通过单元测试可以直接测试某一个类的某个方法，而不用每次测试都运行整个程序。不仅节省时间，也更加有针对性，能更直接地发现代码中的错误，并改正，对开发大有裨益。