## AdminLTE模板
  注意引入样式的版本，版本冲突有可能造成样式丢失
app.js:封装了模板页面中按钮点击问题
font-awesome.min.css：封装了页面中小图标，虽然是基于bootstrap开发的，但是和其他前端框架能完美契合

### 模板换肤
<body class="hold-transition skin-blue" data-spy="scroll" data-target="#scrollspy">
其中skin-blue为颜色设定，有以下几种可供选择：
skin-blue	skin-blue-light	
skin-yellow	skin-yellow-light	
skin-green	skin-green-light	
skin-purple	skin-purple-light	
skin-red	skin-red-light	
skin-black	skin-black-light
添加sidebar-mini属性，可以是菜单栏合并时显示图标

### 导航栏
ul添加**data-widget="tree"**属性，同时控制导航栏隐藏的a标签修改为**data-toggle="push-menu"**属性，通过以下js根据路径控制高亮及展开：
<#--控制导航栏的js-->
<script>
  $("ul.treeview-menu a").each(function () {
    if (window.location.href.startsWith(this.href)) {
      $(this).parent("li").addClass("active");
      $(this).parents().parents().parents("li").addClass("active");
    }
  });
注意：不用引用app.js，如果用之前的方法，利用app.js控制，则需要将上面的**data-toggle**属性修改为**data-toggle="offcanvas"**
(d-vote使用了原生模板)
