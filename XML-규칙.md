# 파일 규칙
xml 파일의 이름은 **집합 이름_파일 고유 이름** 으로 명명합니다.
예시) 집합이 activity고 파일 고유 이름이 login이면 **activity_login.xml**

xml 파일은 대문자를 허용하지 않기에 여러 단어더라도 전부 소문자로 붙여서 명명합니다.
예시) 집합이 menu고 파일 고유 이름이 toolbar이면 menu_toolBar.xml이나 menu_tool_bar.xml이 아닌 **menu_toolbar.xml**

# id 규칙
id는 snake case를 따르며, **뷰 이름_파일 고유 이름_부모 이름_자신 이름**으로 명명합니다.  
예시) 뷰 이름이 view고, 파일 이름이 activity_login.xml이고, 부모의 이름이 parent고, 자신의 이름이 child면 **view_login_parent_child**  

만약 부모가 루트일 경우에는 부모의 이름을 쓰지 않습니다.  
예시) 뷰 이름이 view고, 파일 이름이 activity_login.xml이고, 자신의 이름이 my고, 부모가 루트면 **view_login_my**  

뷰 이름이 한 단어이면 그대로 쓰고, 두 단어 이상이면 첫 글자만 씁니다.  
예시) 뷰 이름이 **view면 view_...**, 뷰 이름이 TextView이면 **tv_...**  

부모의 이름이나 자신의 이름 자체는 camel case를 따르되, 최대한 단순하게 지어 한 단어가 되도록 합니다.
예시) 뷰 이름이 view고, 자신의 이름이 table content이면 **tableContent**로 짓되, **단순하게 지어 content로 짓는 것을 추천합니다.**

어떤 종류이건 버튼일 경우에는 뷰 이름을 **button**으로 통일합니다.  
예시) 뷰 이름이 Button이든, ImageButton이든, RadioButton이든 **button_...**  