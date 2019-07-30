# BaseController 类

`BaseController` 类在 php-mvc 中是控制器基类, 所有可访问的控制器都必须直接或间接的继承自 `BaseController` 类.  

## 示例

```php
<?php
//引入BaseController类
use link\hefang\mvc\controllers\BaseController;
//引入视图基类
use link\hefang\mvc\views\BaseView;
//定义UserController类
//每个类为一个控制器, 默认情况下类名为控制器名
//比如: 类名为 UserController, 则控制器名为user
class UserController extends BaseController{

    /**
     * 在控制器类中每一个公共(public)且返回值为BaseView及其子类的方法都是一个动作(action)
     * 默认情况下可以通过"/模块名/控制器名/动作名.格式"访问到该方法
     * 在方法中处理访问, 并返回结果(View)
     * @return BaseView
     */
    public function index(): BaseView {
        //返回对应的模板视图
        //模板视图具体用法主见 模板视图帮助文档
        return $this->_template();
    }

    /**
     * 默认情况下模块名为控制器类所在命令空间名, 
     * 可以重写该静态方法自定义模块名
     * @return string
     */
    public static module():string {
        return "模块名"
    }

    /**
     * 默认情况下控制器名就控制器类名(不包含Controller)
     * 可以重写该静态方法自定义控制器名
     * @return string
     */
    public static name():string {
        return "控制器名"
    }
    
    /**
     * 只要直接或间接继承自BaseController类, 框架都会认为该类是一个控制器
     * 重写该静态方法并返回 false 可以让框架在查找控制器时忽略该类
     * @return bool
     */
    public static function isController(): bool
    {
        return true;
    }
}
```