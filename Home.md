#Lab1 Documentation
##How To Use?
    see lab1 specification.doc
##Implementation
###What we change?
    1. 改动了饮料生成方式。进一步简化了main函数，将饮料生成的详细代码放到BeverageProducer中
    2. 去掉了条件分支语句。将if-else改成switch-case，使代码显得更简洁，添加新功能的时候也更方便
    3. 为了添加新的饮料，在BeverageProducer的switch语句中加了一个case: "decaf mocha",并在此case中实例化了order。然后写了相应的单元测试并通过。
    4. 为代码添加注释。使代码便于阅读
    5. 把size数据写到size_label中，并用循环代替if-else这样以后扩展新的size只要更改size_label和对应CoffeeBase和TeaBase中的size_price就可以了
    6. 新增了BeverageProducerMulti类来增加了对多重订单的支持，与单一订单的BeverageProducer相对应，并在main函数中对订单格式进行判断调用相应的类进行解析。如此便可以很方便地增添新的订单格式，只需新增对应的类并在main函数中对订单格式进行判断即可。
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
    1.读懂代码的重要性：这次Lab主要工作是改代码，所以读懂代码是重要的前提。尤其是向遇到像这次Lab这样没有注释的代码的时候，一定要先弄懂复杂的继承和组合关系，否则贸然改代码可能会引起更多的错误。
    2.注释的重要性：当我们进行多人开发或者维护代码的时候，代码注释显得非常重要。这不仅能让开发人员更好的读懂代码，而且遇到bug时也能很快锁定bug位置。
    3.单元测试的重要性：单元测试能在一定程度上保证每个模块的正确性，能在开发阶段能及时发现一些错误。好的单元测试应该能包含尽量多的情况分支。
    4.设计模式的重要性：开发时应该考虑到日后需要的维护和更新，并在设计框架的时候为可能的变化留下一些接口。从而避免了日后产生新的需求却无法满足或者改动代价太大的问题。
    5.协作交流的重要性：通过团队协作对任务进行分工，共同对项目的内容进行讨论，在项目的进行中关于遇到的具体问题进行交流，这些都在项目的完成中起到了关键的作用。
// 还可以再写点，不过这个好像没有snapshot，大家在本地改好贴上来吧