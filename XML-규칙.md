# id 규칙
id는 snake case를 따르며, **뷰 이름_부모 이름_자신 이름**으로 명명합니다.  
예시) 뷰 이름이 view고, 부모의 이름이 parent고, 자신의 이름이 child면 **view_parent_child**  

만약 부모가 루트일 경우에는 부모의 이름을 쓰지 않습니다.  
예시) 뷰 이름이 view고, 자신의 이름이 my고, 부모가 루트면 **view_my**  

뷰 이름이 한 단어이면 그대로 쓰고, 두 단어 이상이면 첫 글자만 씁니다.  
예시) 뷰 이름이 **view면 view_...**, 뷰 이름이 TextView이면 **tv_...**  

부모의 이름이나 자신의 이름 자체는 camel case를 따르되, 최대한 단순하게 지어 한 단어가 되도록 합니다.
예시) 뷰 이름이 view고, 자신의 이름이 table content이면 **tableContent**로 짓되, **단순하게 지어 content로 짓는 것을 추천합니다.**

어떤 종류이건 버튼일 경우에는 뷰 이름을 **button**으로 통일합니다.  
예시) 뷰 이름이 Button이든, ImageButton이든, RadioButton이든 **button_...**  

외부는 최대한 고려하지 않고 내부만 고려합니다. 즉, 일반적인 id라도 파일 이름이 id에 들어가지 않게 짓습니다.  
예시) time_table.xml 내부의 뷰이고, 뷰 이름이 TextView이고 자신의 이름이 title이면 tv_timeTable_title이라 짓지 말고 **tv_tile**이라고 짓습니다.  