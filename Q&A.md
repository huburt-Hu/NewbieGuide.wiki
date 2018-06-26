## Q&A

### 引导层中xml控件对齐方式

通常同类库都是采用高亮的相对位置展示引导内容，但自定义的程度不高，并且通过代码调整位置也比较繁琐，本库采用自定义xml的方式展示引导内容，可以实现完美的自定义。但是在使用中可能会遇到引导内容无法对齐，或者不用手机屏幕，引导内容移动的问题。其实这些问题都是因为自定义xml的更布局与anchor（默认是DecorView）不同导致的。


###  部分手机出现引导层显示异常，如本应高亮部分变成黑色？

在Manifest中指定开启显示引导层activity的硬件加速


###  引导层显示，但是高亮的view并没有高亮

在显示引导层的时候确保高亮的view已显示在界面上，可以使用view.post或者addGlobal


###  从旧版本升级到v2.1.0时发生错误：java.lang.ClassCastExcetion:java.lang.Boolean cannot be cast to java.lang.Integer;

由于v2.1.0修改了Controller.java中label的SharedPreferences存储类型为int，之前版本为boolean。如果从之前版本升级到v2.1.0，会出现这个错误，修复方式是修改之前使用的label

### 升级到v2.2.1编译错误

2.2.1版本调整了OnLayoutInflatedListener接口的方法，新增了一个参数Controller方便page控制
```
public interface OnLayoutInflatedListener {

    /**
     * @param view       {@link com.app.hubert.guide.model.GuidePage#setLayoutRes(int, int...)}方法传入的layoutRes填充后的view
     * @param controller {@link Controller}
     */
    void onLayoutInflated(View view, Controller controller);
}
```
升级到2.2.0需要将该接口的所有实现（匿名类）添加controller入参。
