# id 규칙
id는 **뷰 이름_부모 이름_자신 이름**으로 명명합니다.  
예시) 뷰 이름이 view고, 부모의 이름이 parent고, 자신의 이름이 child면 view_parent_child  

만약 부모가 루트일 경우에는 부모의 이름을 쓰지 않습니다.  
예시) 뷰 이름이 view고, 자신의 이름이 my고, 부모가 루트면 view_my  

뷰 이름이 한 단어이면 그대로 쓰고, 두 단어 이상이면 첫 글자만 씁니다.  
예시) 뷰 이름이 view면 view_..., 뷰 이름이 TextView이면 tv_...  

어떤 종류이건 버튼일 경우에는 뷰 이름을 **button**으로 통일합니다.  
예시) 뷰 이름이 Button이든, ImageButton이든, RadioButton이든 button_...  
