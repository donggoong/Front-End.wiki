# 📌 wp-theme
## ✔️ 자바스크립트 플러그인으로 다양한 디자인 효과 적용
   ### 💻 code
   <details>
   <summary>carousel_3d.js</summary>

   <blockquote>
   <details>
   <summary>code</summary>

   ```js
   function carousel3d(el, interval_delay, rotate_duration) {
       var el = $(el)
       var face_cnt = $(el).find(".polygon3d").children("*").size()
       var face_width
       var degree
       var ab
       var delta
       var radian
       var bc
     
     function set_polygon() {
       face_width = $(el).find(".polygon3d").children("*").innerWidth()
       ab = face_width * 0.5
       degree = (360 / face_cnt)
       delta = (180 - degree) * 0.5
       radian = delta / 180 * Math.PI
       bc = Math.tan(radian) * ab // tan(r) = bc / ab   
       for (i = 1; i <= face_cnt; i++) {
         $(el).find(".polygon3d").children("*:nth-child(" + i + ")").css({
           "transform": "rotateY(" + (i - 1) * -degree + "deg) translateZ(" + bc + "px)",
         }).addClass("imgbox"+i)
         $(el).find(".polygon3d").children("*:first-child").addClass("active")
         $(el).find(".polygon3d").css({ "transform": "translateZ(" + -bc + "px)" })
         $(".indicator button:nth-child("+i+")").addClass("btn"+i).attr("data-n",i)
         $(".indicator button:first-child").addClass("active")
       } //for
     }//fn
     set_polygon()
     $(window).resize(function () {
       set_polygon()
     })//win event
   
     var n = 1
     var flag = false
     var rotate_degree
     var interval_delay = interval_delay
     var rotate_duration = rotate_duration
     var intervalID
     var timeoutID
     $(el).find(".polygon3d").css({ "transition": "transform " + rotate_duration * 0.001 + "s" })
     intervalID = setInterval(function () {
       n++
       change()
     }, interval_delay)//interval
   
     function change(){
       rotate_degree = (n - 1) * degree
       $(el).find(".polygon3d").css({
         "transform": "translateZ(" + -bc + "px)  " + "rotateY(" + rotate_degree + "deg)"
       })//css
       $(el).find(".polygon3d").children("*").removeClass("active")
       $(el).find(".polygon3d").children(".imgbox"+n).addClass("active")
       $(el).find(".indicator button").removeClass("active")
       $(el).find(".btn"+n).addClass("active") 
       if(n > face_cnt){
         $(el).find(".polygon3d").children("*").removeClass("active")
         $(el).find(".polygon3d").children(".imgbox1").addClass("active")
         $(el).find(".indicator button").removeClass("active")
         $(el).find(".btn1").addClass("active") 
       }
       if(n < 1){
         $(el).find(".polygon3d").children("*").removeClass("active")
         $(el).find(".polygon3d").children(".imgbox"+face_cnt).addClass("active")
         $(el).find(".indicator button").removeClass("active")
         $(el).find(".btn"+face_cnt).addClass("active") 
       }
       setTimeout(function () {
         flag = true
         if (n > face_cnt || n < 1) {
           if(n > face_cnt){n = 1}
           if(n < 1){n = face_cnt}
           rotate_degree = (n - 1) * degree
           $(el).find(".polygon3d").css({
             "transition-duration": "0s",
             "transform": "translateZ(" + -bc + "px)  " + "rotateY(" + rotate_degree + "deg)"
           })//css
           $(el).find(".polygon3d").css("transform")//this code make can control transition-duration 
           $(el).find(".polygon3d").css({ "transition": "transform " + rotate_duration * 0.001 + "s" })
         }//if
       }, rotate_duration)//timeout
     }//fn change
   
     function autoplay(){
       clearInterval(intervalID)
       clearTimeout(timeoutID)
       timeoutID = setTimeout(function(){
         intervalID = setInterval(function () {
           n++
           change()
         }, interval_delay)//interval
       })//timeoutUD 
     }//fn autoplay
   
     $(".indicator button").click(function(){
       if(flag === false){return false}
       flag = false
       n = $(this).attr("data-n")
       change()
       autoplay()
     })
   
     $(".next").click(function(){
       if(flag === false){return false}
       flag = false
       n ++
       change()
       autoplay()
     })
     $(".prev").click(function(){
       if(flag === false){return false}
       flag = false
       n --
       change()
       autoplay()
     })
   }//fn 
   ```
   </details>
   <details>
   <summary>Image</summary>

   ![carousel_3d](https://github.com/donggoong/Front-End/assets/96469635/583c5ef2-2c1f-4f1f-a0d6-bb7de33d675f)
   </details> 
   </blockquote>
   </details>
   <details>
   <summary>flipBook.js</summary>

   <blockquote>
   <details>
   <summary>code</summary>

   ```js
   function flipBook(el) {
       this.el = $(el)
       this.sheetCnt = this.el.children('.sheet').size()
       this.flip(1)
   }
     
   flipBook.prototype.flip = function (n) {
     //flip position
     
     if (n > 1 && n <= this.sheetCnt) {
       this.el.addClass('active').removeClass('deactive')
     } else if (n > this.sheetCnt) {
       this.el.addClass('deactive').removeClass('active')
     }else{
       this.el.removeClass('active deactive')
     }
   
     //flip sheet
   
     var z
     if (n === this.sheetCnt + 1) {
   
       z = this.sheetCnt - 1
       this.el.children('.sheet' + n).prevAll('.sheet').each(function () {
         z-- //n is 4, z to 3
         $(this).css({ 'z-index': z })
       })//prev
       this.el.children('.sheet' + (n - 1)).css({ 'z-index': this.sheetCnt-1 })
   
       this.el.children('.sheet' + (n - 1)).prevAll('.sheet').addClass('active')
       this.el.children('.sheet' + (n - 1)).addClass('active')
   
     } else {
       z = this.sheetCnt
       this.el.children('.sheet' + n).prevAll('.sheet').each(function () {
         z-- //n is 4, z to 3
         $(this).css({ 'z-index': z })
       })//prev
       z = this.sheetCnt - n
       this.el.children('.sheet' + n).css({ 'z-index': z })
   
       z = this.sheetCnt - n - 1
       this.el.children('.sheet' + n).nextAll('.sheet').each(function () {
         z--
         $(this).css({ 'z-index': z })
       })//next
       this.el.children('.sheet' + n).prevAll('.sheet').addClass('active')
       this.el.children('.sheet' + n).removeClass('active')
       this.el.children('.sheet' + n).nextAll('.sheet').removeClass('active')
     }//if end
   }
   ```
   </details>
   <details>
   <summary>Image</summary>

   ![flipBook](https://github.com/donggoong/Front-End/assets/96469635/bb05ff69-623e-44f8-b708-7812856027f2)
   </details> 
   </blockquote>
   </details>
   <details>
   <summary>type_effect.js</summary>

   <blockquote>
   <details>
   <summary>code</summary>

   ```js
   function Type_effect(container, type_speed) {
     //----------------------------------------------------------//
     //초기화 조건 체크 변수 선언
     //----------------------------------------------------------//
     this.container_length = $(container).length;
     this.obj_length = $(container + ">*:only-child").length;
     this.type_speed = type_speed
     //----------------------------------------------------------//
     //초기화 조건 체크 후 변수와 함수 설정
     //----------------------------------------------------------//
     if (this.container_length === 1 && this.obj_length === 1 && this.type_speed > 0) {
       this.container = $(container);
       var org = this.org = this.container.children("*:only-child")
       var obj = this.obj = this.org.clone();
       this.obj.addClass("addTypeEffectCursor")
       this.obj.attr("alt", "")
       var setSize = this.setSize = function () {
         if (org.parent().css('display') === 'none') return false
         obj.css({
           "position": "absolute",
           "top": org.position().top,
           "left": org.position().left,
           "width": org[0].getBoundingClientRect().width,
           "height": org[0].getBoundingClientRect().height,
         })//css
       }
       setSize()
       $(window).resize(function () {
         setSize()
       }).scroll(function () {
         setSize()
       })
       this.container.append(this.obj)
       this.org.css("opacity", "0")
       this.html = this.org.html()
       this.html = $.parseHTML(this.html)
       this.obj.empty()
   
       if (this.html.length != 0) {
         this.state = "set" //this.state = "finish"
         this.toggle_state = false
         this.target_node = null
         this.after_target_node = this.html[0] //this.after_target_node = this.html[this.html.length-1]
         this.parent_node = null
         this.after_parent_node = null
         this.parent_obj = null
         this.after_parent_obj = this.obj
         this.intervalId = null
         this.type_str = ""
         this.cnt = 0
       } else {
         console.log("Type_effect element is empty!");
         return false
       }
     } else {
       console.log("Type_effect setting is wrong!");
       return false;
     }
   }
   //----------------------------------------------------------//
   //이벤트 호출 함수
   //----------------------------------------------------------//
   Type_effect.prototype.play = function (fn) {
     this.setSize()
     if (this.toggle_state === true) {
       this.toggle_state = false;
       this.state = "play"
     }
     if (this.state === "play" || this.state == undefined || this.state === "finish") { return false; }
     if (this.state === "reverse") {
       this.state = "play"
     }
     if (this.state === "set") {
       this.state = "play"
       this.insert_node(fn)
     }
   }
   Type_effect.prototype.reverse = function (fn) {
     this.setSize()
     if (this.toggle_state === true) {
       this.toggle_state = false;
       this.state = "reverse"
     }
     if (this.state === "reverse" || this.state == undefined || this.state === "set") { return false; }
     if (this.state === "play") {
       this.state = "reverse"
     }
     if (this.state === "finish") {
       this.state = "reverse";
       this.remove_node(fn)
     }
   }
   Type_effect.prototype.toggle = function (fn) {
     this.setSize()
     if (this.state == undefined || this.toggle_state === true) {
       return false;
     }
     this.toggle_state = true;
     if (this.state === "set") {
       this.insert_node(fn)
     } else if (this.state === "finish") {
       this.remove_node(fn)
     }
   }
   //----------------------------------------------------------//
   //노드 삽입 함수
   //----------------------------------------------------------//
   Type_effect.prototype.insert_node = function (fn) {
     if (this.state === "reverse") {
       this.after_target_node = this.target_node
       this.after_parent_node = this.parent_node
       this.after_parent_obj = this.parent_obj
       this.remove_node(fn)
       return false;
     }
     if (this.after_target_node === null) {
       if (this.after_parent_node === null) {
         this.target_node = null
         this.after_target_node = this.html[this.html.length - 1]
         this.parent_node = null
         this.after_parent_node = null
         this.parent_obj = null
         this.after_parent_obj = this.obj
         this.intervalId = null
         this.type_str = ""
         this.str = ""
         this.cnt = 0
         if (this.toggle_state === false) {
           this.state = "finish"
         } else {
           this.state = "reverse"
           this.remove_node()
         }
         try {
           fn()
         } catch {
   
         }
       } else {
         this.after_target_node = this.after_parent_node.nextSibling
         this.after_parent_node = this.after_parent_node.parentElement
         this.after_parent_obj = this.after_parent_obj.parent()
         this.insert_node(fn)
       }
       return false
     } else {
       this.target_node = this.after_target_node
       this.parent_node = this.after_parent_node
       this.parent_obj = this.after_parent_obj
     }
     if (this.target_node.nodeType === 1) {
       this.parent_obj.append(this.target_node.outerHTML)
       this.after_target_node = this.target_node.firstChild
       this.after_parent_node = this.target_node
       this.parent_obj.children("*:last-child").empty()
       this.after_parent_obj = this.parent_obj.children("*:last-child")
       this.insert_node(fn)
     } else if (this.target_node.nodeType != 1 && this.target_node.nodeType != 3) {
       this.after_target_node = this.target_node.nextSibling
       this.insert_node(fn)
     } else if (this.target_node.nodeType === 3) {
       this.insert_type(fn)
     }
   }
   //----------------------------------------------------------//
   //타이핑 삽입 함수
   //----------------------------------------------------------//
   Type_effect.prototype.insert_type = function (fn) {
     this.container.find("*").removeClass("addTypeEffectCursor")
     this.parent_obj.addClass("addTypeEffectCursor")
     this.str = this.target_node.nodeValue
   
     this.intervalId = setInterval(() => {
       if (this.state === "reverse") {
         clearInterval(this.intervalId)
         this.remove_type()
         return false;
       }
       if (this.cnt <= this.str.length) {
         this.type_str = this.str.slice(0, this.cnt)
         if (this.parent_obj.contents().length != 0 && this.parent_obj.contents()[this.parent_obj.contents().length - 1].nodeType === 3) {
           this.parent_obj.contents()[this.parent_obj.contents().length - 1].remove()
         }
         this.parent_obj.append(this.type_str)
         this.cnt++
   
       } else {
         clearInterval(this.intervalId)
         this.after_target_node = this.target_node.nextSibling
         this.cnt = 0
         this.type_str = ""
         this.insert_node(fn)
         return false
       }
     }, this.type_speed)
   }
   //----------------------------------------------------------//
   //노드 제거 함수
   //----------------------------------------------------------//
   Type_effect.prototype.remove_node = function (fn) {
     if (this.state === "play") {
       this.after_target_node = this.target_node
       this.after_parent_node = this.parent_node
       this.after_parent_obj = this.parent_obj
       this.insert_node(fn)
       return false;
     }
     if (this.after_target_node === null) {
       if (this.after_parent_node === null) {
         this.target_node = null
         this.after_target_node = this.html[0]
         this.parent_node = null
         this.after_parent_node = null
         this.parent_obj = null
         this.after_parent_obj = this.obj
         this.intervalId = null
         this.type_str = ""
         this.str = ""
         this.cnt = 0
         if (this.toggle_state === false) {
           this.state = "set"
         } else {
           this.state = "play"
           this.insert_node(fn)
         }
         try {
           fn()
         } catch {
   
         }
       } else {
         this.after_target_node = this.after_parent_node.previousSibling
         this.after_parent_node = this.after_parent_node.parentElement
         this.after_parent_obj = this.after_parent_obj.parent()
         this.after_parent_obj.children("*:last-child").remove()
         this.remove_node(fn)
       }
       return false
     } else {
       this.target_node = this.after_target_node
       this.parent_node = this.after_parent_node
       this.parent_obj = this.after_parent_obj
     }
     if (this.target_node.nodeType === 1) {
       this.after_target_node = this.target_node.lastChild
       this.after_parent_node = this.target_node
       this.after_parent_obj = this.parent_obj.children("*:last-child")
       this.remove_node(fn)
     } else if (this.target_node.nodeType != 1 && this.target_node.nodeType != 3) {
       this.after_target_node = this.target_node.previousSibling
       this.remove_node(fn)
     } else if (this.target_node.nodeType === 3) {
       this.remove_type(fn)
     }
   }
   //----------------------------------------------------------//
   //타이핑 제거 함수
   //----------------------------------------------------------//
   Type_effect.prototype.remove_type = function (fn) {
     this.container.find("*").removeClass("addTypeEffectCursor")
     this.parent_obj.addClass("addTypeEffectCursor")
     this.str = this.parent_obj.contents()[this.parent_obj.contents().length - 1].nodeValue.replace(/\s+/, ' ')
     this.cnt = this.str.length
     this.intervalId = setInterval(() => {
       if (this.state === "play") {
         clearInterval(this.intervalId)
         this.insert_type()
         return false;
       }
       if (this.cnt >= 0) {
         this.type_str = this.str.slice(0, this.cnt)
         if (this.parent_obj.contents().length != 0 && this.parent_obj.contents()[this.parent_obj.contents().length - 1].nodeType === 3) {
           this.parent_obj.contents()[this.parent_obj.contents().length - 1].remove()
         }
         this.parent_obj.append(this.type_str)
         this.cnt--
       } else {
         clearInterval(this.intervalId)
         this.after_target_node = this.target_node.previousSibling
         this.cnt = 0
         this.type_str = ""
         this.remove_node(fn)
         return false
       }
     }, this.type_speed)
   }
   ```
   </details>
   <details>
   <summary>Image</summary>

   ![type_effect](https://github.com/donggoong/Front-End/assets/96469635/9b1d5bde-927b-40fa-b05b-fa6f144027a7)
   </details> 
   </blockquote>
   </details>

## ✔️ 워드프레스의 플러그인을 이용해 다양한 기능 구현
   ### 📷 View
   <details>
   <summary>WP-Members</summary>

   <blockquote>
   <details>
   <summary>로그인</summary>

   ![login](https://github.com/donggoong/Front-End/assets/96469635/6395e5e4-379c-4f76-ad2d-314b62f0ab5e)
   </details>
   <details>
   <summary>회원가입</summary>

   ![signup](https://github.com/donggoong/Front-End/assets/96469635/b93e57fb-54f2-4c23-9ead-2fb57d23929f)
   </details>
   <details>
   <summary>회원정보</summary>

   ![profile](https://github.com/donggoong/Front-End/assets/96469635/aac79bcf-fe95-4ca0-a27a-85deb418300e)
   </details>
   </blockquote>
   </details>
   <details>
   <summary>KBoard</summary>

   <blockquote>
   <details>
   <summary>게시판 문의</summary>

   ![contact](https://github.com/donggoong/Front-End/assets/96469635/5f50eacf-5a1d-400f-bb79-284bfaff7e9c)
   </details>
   <details>
   <summary>공지사항</summary>

   ![notice](https://github.com/donggoong/Front-End/assets/96469635/a98ed4cc-bb83-4eae-a215-18da9dcbfd98)
   </details>
   <details>
   <summary>자유게시판</summary>

   ![freeboard](https://github.com/donggoong/Front-End/assets/96469635/d73c52bd-7c4c-4da9-9be8-1a8aa4a53999)
   </details>
   </blockquote>
   </details>
   <details>
   <summary>contact form 7</summary>

   <blockquote>
   <details>
   <summary>이메일 문의</summary>

   ![contact_email](https://github.com/donggoong/Front-End/assets/96469635/8da2190e-f0a6-4982-b2f3-a092930b6def)
   </details>
   </blockquote>
   </details>
   <details>
   <summary>Ultimate FAQ</summary>

   <blockquote>
   <details>
   <summary>FAQ</summary>

   ![faq](https://github.com/donggoong/Front-End/assets/96469635/7b449b7c-abcd-4025-8e9b-0520443df096)
   </details>
   </blockquote>
   </details>
   <details>
   <summary>YouTube Playlist Player</summary>

   <blockquote>
   <details>
   <summary>홍보영상</summary>

   ![youtube](https://github.com/donggoong/Front-End/assets/96469635/96f525ab-e66c-48cc-ae72-cf29753244fd)
   </details>
   </blockquote>
   </details>