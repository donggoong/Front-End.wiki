# 📌 To-Do List
## ✔️ 메인 페이지
- 로그인과 비로그인시의 화면이 다르게 구현 비로그인으로 브라우저 접속 시 강제로 로그인 페이지로 이동
- 회원 탈퇴시 Firebase안의 사용자 정보와 파일을 삭제 후 회원탈퇴
- 일정 완료 처리와 일정 검색, 일정 삭제 기능 구현
- IntersectionObserver API를 이용한 인피니티 스크롤 이벤트 구현

### 💻 code
<details>
<summary>CompHeader</summary>

<blockquote>
<details>
<summary>CompHeader.jsx</summary>

```js
import React, { useContext } from 'react';
import CompLoggedBefore from './CompLoggedBefore';
import CompLoggedAfter from './CompLoggedAfter';
import { Appcontext } from '../../App';

const CompHeader = () => {
  const {_isLogged} = useContext(Appcontext)
  return (
    <header>
      <img className="pin" src={require(`../../assets/img/common/pin.png`)} alt="" />
      {(_isLogged===false)&&<CompLoggedBefore/>}
      {(_isLogged===true)&&<CompLoggedAfter/>}
    </header>
  );
};

export default CompHeader;
```
</details>
<details>
<summary>CompLoggedAfter.jsx</summary>

```js
import React from 'react';
import { auth, fnDeleteUser, fnSignOut } from '../../fb/auth';
import { useContext } from 'react';
import { Appcontext } from '../../App';
import { fnDeleteDirectory } from '../../fb/storage';
import { fnDeleteCollection } from '../../fb/db';

const CompLoggedAfter = () => {
  const {navi,_setShowLoader,_setFadeOut} = useContext(Appcontext)
  const fnSignOutHandler = async function(){
    const result = window.confirm('로그아웃하시겠습니까?')
    if(!result) return
    _setShowLoader(true)
    await fnSignOut(_setFadeOut)
    _setFadeOut(true)
    
  }
  const fnDeresgisterHandler = async function(){
    if(auth.currentUser.email === 'fegejad638@rockdian.com'){
      alert('테스트 아이디는 탈퇴 권한이 주어지지 않습니다.')
      return false
    }
    const result = window.confirm('회원님과 관련된 모든 정보가 삭제됩니다.\n회원 탈퇴를 하시겠습니까?')
    if(!result) return
    _setShowLoader(true)
    await fnDeleteCollection(auth.currentUser.uid)
    await fnDeleteDirectory(auth.currentUser.uid)
    await fnDeleteUser(_setFadeOut)
    alert('회원탈퇴가 완료되었습니다.')
    _setFadeOut(true)
    navi('/signin')
  }
  return (
    <div className='logged-after'>
      <p className='user'>
        <img src={auth.currentUser.photoURL} alt="" />
        <span>
          <em>{auth.currentUser.displayName}님 환영합니다.</em>
          <em>{auth.currentUser.email}</em>
        </span>
      </p>
      <p className='btns'>
        <button onClick={fnSignOutHandler}>
          <img src={require('../../assets/img/header/btn-sign-out.png')} alt="" />
        </button>
        <button onClick={fnDeresgisterHandler}>
          <img src={require('../../assets/img/header/btn-deresgister.png')} alt="" />
        </button>
      </p>
    </div>
  );
};

export default CompLoggedAfter;
```
</details>
<details>
<summary>CompLoggedBefore.jsx</summary>

```js
import React from 'react';
import { Link } from 'react-router-dom';

const CompLoggedBefore = () => {
  return (
    <div className='logged-before'>
      <Link to={'/signin'}>
        <img src={require('../../assets/img/header/btn-sign-in.png')} alt="" />
      </Link>
      <Link to={'/signup'}>
        <img src={require('../../assets/img/header/btn-register.png')} alt="" />
      </Link>
    </div>
  );
};

export default CompLoggedBefore;
```
</details>
</blockquote>
</details>
<details>
<summary>CompHome</summary>

<blockquote>
<details>
<summary>CompHome.jsx</summary>

```js
import React, { useContext } from 'react';
import CompHomeOutput from './CompHomeOutput';
import { Appcontext } from '../../App';
import CompListLoader from '../comploader/CompListLoader';

const CompHome = () => {
  const {_isPending} = useContext(Appcontext)
  return (
    <section className='section-home'>
      {
        (_isPending)?
        <CompListLoader/>
        :
        <CompHomeOutput/>
      }
    </section>
  );
};

export default CompHome;
```
</details>
<details>
<summary>CompHomeOutput.jsx</summary>

```js
import React, { useContext, useEffect, useRef, useState, useTransition } from 'react';
import { Link } from 'react-router-dom';
import { Appcontext } from '../../App';
import CompItem from './CompItem';
import { fnGetDocs } from '../../fb/db';
import { auth } from '../../fb/auth';

const CompHomeOutput = () => {
  const {_docsCnt,_nextDoc,_setNextDoc,_docsArr,_setDocsArr,_docsOutputArr,_setDocsOutputArr,_setDocsLoadedCnt,_scrollPostion,_setScrollPostion} = useContext(Appcontext)
  const refScrollTrigger = useRef()
  const refScrollWrap = useRef()
  const refInput = useRef(false)
  let refIsSearch = useRef()
  const [_isActive,_setIsActive] = useState(false)
  const [_searchText,_setSearchText] = useState('')
  const [isWating,startTransition] = useTransition()

  const fnScrollHandler = function(e){
    //$(window).offset().top->window.scrollY
    _setScrollPostion(e.target.scrollTop)
  }

  const fnSearchInputHandler = function(e){
    _setSearchText(e.target.value);
    startTransition(()=>{
      _setDocsOutputArr(_docsArr.filter(v=>v.data().title.includes(e.target.value)))
    })
    /* v.data().title.includes(e.target.value) */
  }

  const fnSearchClickHandler = function(e){
    refInput.current.focus()
    _setSearchText('');
    _setIsActive(c=>!c)
    _setDocsOutputArr([..._docsArr])
    refIsSearch.current = !refIsSearch.current
  }

  const fnSubmitHandler = function(e){
    e.preventDefault();
    _setIsActive(false);
    _setSearchText('')
    _setDocsOutputArr([..._docsArr])
    refIsSearch.current = false
  }
  
  useEffect(()=>{
    refScrollWrap.current.scrollTo({top:_scrollPostion,behavior:'smooth'})
    let docsArrRef = [..._docsArr]
    let nextDocRef = _nextDoc
    const observer = new IntersectionObserver(async ([entries])=>{ //한개 일때는 배열로 받아야함
      if((entries.intersectionRatio>0) && (_docsCnt > docsArrRef.length) && !refIsSearch.current){
        /* document.querySelector('.list-container').insertAdjacentHTML('beforeend',`<li>추가된 li</li>`) */
        const {docsArr,nextDoc} = await fnGetDocs(auth.currentUser.uid,2,nextDocRef)
        docsArrRef = [...docsArrRef,...docsArr]
        _setDocsArr(docsArrRef)
        _setDocsOutputArr(docsArrRef)
        _setNextDoc(nextDoc) 
        _setDocsLoadedCnt(c=>c+2)
        nextDocRef = nextDoc
      }else{

      }
    })
    observer.observe(refScrollTrigger.current)

    return(()=>{
      observer.disconnect()
    })
  },[])

  return (
    <>
      <h2><img src={require('../../assets/img/list/title-list.png')} alt="" /></h2>
        <div ref={refScrollWrap} onScroll={fnScrollHandler} className="scroll-wrap">
        {
          (isWating)?
          <img className='searching' src={require('../../assets/img/icons/icons-sandclock.gif')} alt="" />
          :
            (_docsArr.length)?
            <ul className='list-container'>
              {_docsOutputArr.map(v=><CompItem key={v.data().timestamp} docid={v.id} data={v.data()}/>)}
            </ul>
            :
            <img className='no-list' src={require('../../assets/img/list/alert-no-list.png')} alt="" />
        }
        <div ref={refScrollTrigger} className="scroll-trigger"></div>
      </div>
      <form onSubmit={fnSubmitHandler} className={`search-form ${_isActive?'active':''}`}>
        <input ref={refInput} onChange={fnSearchInputHandler} value={_searchText} type="text" placeholder='검색어를 입력하세요'/>
      </form>
      <p className='btn-wrap'>
          <Link to={'/add'}><img src={require('../../assets/img/list/btn-add-list.png')} alt="" /></Link>
          <button onClick={fnSearchClickHandler}><img src={require('../../assets/img/list/search.png')} alt="" /></button>
      </p>
      
    </>
  );
};

export default CompHomeOutput;
```
</details>
<details>
<summary>CompItem.jsx</summary>

```js
import React, { useContext } from 'react';
import { Link } from 'react-router-dom';
import { Appcontext } from '../../App';
import { fnDeleteObject } from '../../fb/storage';
import { fnDeleteDoc, fnUpdateDoc } from '../../fb/db';

const CompItem = ({data,docid}) => {
  let {date,time,title,outputUrl,storageUrl,uid,completed} = data
  const {auth,navi,_setShowLoader,_setFadeOut,_docsLoadedCnt,fnGetDataHandler} = useContext(Appcontext)

  const fnCompletedHandler = async function(){
    let question
    if(completed){
      question= '일정을 복원 하시겠습니까?'
      completed = false
    }else{
      question= '일정을 완료처리 하시겠습니까?'
      completed = true
    }
    if(!window.confirm(question)) return false
    await fnUpdateDoc(uid,docid,{completed})
    fnGetDataHandler(auth.currentUser,_docsLoadedCnt)
  }

  const fnDeleteDocHandler = async function(){
    if(auth.currentUser.email === 'fegejad638@rockdian.com'){
      alert('테스트 아이디는 삭제 권한이 주어지지 않습니다.')
      return false
    }
    const result = window.confirm('일정을 삭제하시겠습니까?')
    if(!result) return
    _setShowLoader(true)
    storageUrl && await fnDeleteObject(storageUrl)
    await fnDeleteDoc(uid,docid)
    alert('일정을 삭제했습니다.\n일정목록으로 이동합니다.')
    navi('/')
    _setFadeOut(true)
  }

  return (
    <li className={completed?'completed':''}>
      <Link to={`/detail/${docid}`}>
        <img src={outputUrl} alt="" className="thumbnail" />
        <div className="metabox">
          <p>
            <time className='date'><img src={require('../../assets/img/icons/icon-calendar.png')} alt="" />{date}</time>
            <time className='time'><img src={require('../../assets/img/icons/icon-clock.png')} alt="" />{time}</time>
          </p>
          <p>
            <em className='title'><img src={require('../../assets/img/icons/icon-pencil.png')} alt="" />{title}</em>
          </p>
        </div>
        <img src={require('../../assets/img/list/more.png')} alt="" className='more'/>
      </Link>
      <div className="btns">
        <button onClick={fnCompletedHandler}><img src={require('../../assets/img/list/check.png')} alt="" /></button>
        <button onClick={fnDeleteDocHandler}><img src={require('../../assets/img/list/delte.png')} alt="" /></button>
      </div>
    </li>
  );
};

export default CompItem;
```
</details>
</blockquote>
</details>
<details>
<summary>firebase</summary>

<blockquote>
<details>
<summary>auth.js</summary>

```js
/* -------------------사용자 삭제------------------- */
export const fnDeleteUser = function(setFadeOut){
  return new Promise((resolve) => {
    deleteUser(auth.currentUser).then(() => {
      resolve()
    }).catch((error) => {
      alert('로그아웃 후 다시 로그인 하신 후 회원탈퇴를 실행해주세요');
      setFadeOut(true)
    });
  })
}
/* -------------------로그아웃------------------- */
export const fnSignOut = function(setFadeOut){
  return new Promise((resolve) => {
    signOut(auth).then(() => {
      resolve()
    }).catch((error) => {
      alert(error.message)
      setFadeOut(true)
    });
  })
}
```
</details>
<details>
<summary>storage.js</summary>

```js
/* -------------------폴더 삭제------------------- */
export const fnDeleteDirectory = function(directoryName){
  return new Promise((resolve) => {
    const directoryRef = ref(storage, directoryName);
    listAll(directoryRef)
      .then((dir) => {
        dir.items.forEach((v) => {
          const fileRef = ref(storage, `${directoryRef.fullPath}/${v.name}`);
          deleteObject(fileRef)
        })
        resolve()
      }).catch((error) => {
        alert(error.message)
      })
  })
}
/* -------------------단일 파일 삭제------------------- */
export const fnDeleteObject = function(directoryName){
  return new Promise((resolve) => {
    const storageRef= ref(storage, directoryName);
    deleteObject(storageRef).then(() => {
      resolve()// 삭제완료
    })
  })
}
```
</details>
<details>
<summary>db.js</summary>

```js
/* -------------------컬렉션 전체 삭제------------------- */
export const fnDeleteCollection = function(collectionName){
  return new Promise((resolve) => {
    const batch = writeBatch(db);
    getDocs(collection(db, collectionName)).then((querySnapshot)=>{
      querySnapshot.forEach((v) => {
        const docRef = doc(db, collectionName, v.id);
        batch.delete(docRef);
      })//forEach
      batch.commit().then(()=>{
        resolve()
      })//batch then
    })//getDoc then
  })
}
/* -------------------문서 업데이트------------------- */
export const fnUpdateDoc = function(collectionName,docid,data){
  return new Promise((resolve) => {
    const docRef = doc(db, collectionName, docid);
    updateDoc(docRef, data).then(()=>{
      resolve()
    })//updateDoc then
  })
}
/* -------------------문서 지우기------------------- */
export const fnDeleteDoc = function(collectionName,docid){
  return new Promise((resolve) => {
    deleteDoc(doc(db, collectionName, docid)).then(()=>{
      resolve()
    })//deleteDoc then
  })
}
```
</details>
</blockquote>
</details>

### 📷 View
<details>
<summary>Image</summary>

![todo_list_home](https://github.com/donggoong/Front-End/assets/96469635/93d108f4-1c67-47ae-a055-7b6eeb1323dd)
</details>

## ✔️ 로그인
- 로그인 시 Promise 비동기 방식으로 Firebase Authentication의 저장된 사용자 인증정보와 사용자가 입력한 값과 비교해서 값이 일치할 때 로그인 허용
- 기억하기 체크 박스를 체크하고 로그인 시 로컬저장소에 저장하여 로그아웃 하기전까지 사용자가 브라우저를 닫았다가 다시 열어도 로그인 상태가 유지

### 💻 code
<details>
<summary>CompSignIn.jsx</summary>

```js
import React from 'react';
import { auth, fnGoogleSignin, fnSendPasswordResetEmail, fnSetPersistence, fnSignOut, fnSignin } from '../../fb/auth';
import { useState } from 'react';
import { useContext } from 'react';
import { Appcontext } from '../../App';
import CompDropdown from './CompDropdown';

const CompSignIn = () => {
  const {_setShowLoader,_setFadeOut} = useContext(Appcontext)
  const [_email,_setEmail] = useState('fegejad638@rockdian.com')
  const [_password,_setPassword] = useState('123123')
  const [_checked,_setChecked] = useState(false)
  const [_dropdown,_setDropdown] = useState('')

  const fnSignInHandler = async function(e){
    e.preventDefault()
    _setShowLoader(true)
    _setEmail('')
    _setPassword('')
    await fnSetPersistence(_checked,_setFadeOut)
    await fnSignin(_email,_password,_setFadeOut)
    if(auth.currentUser.emailVerified){
      alert(`${auth.currentUser.displayName}님 로그인 되었습니다.`)
    }
    else{
      alert('이메일 인증 후 다시 로그인해주세요.')
      await fnSignOut(_setFadeOut)
    }
    _setFadeOut(true)
  }

  const fnSignInPopupHandler = async function(){
    _setShowLoader(true);
    await fnGoogleSignin(_setFadeOut);
    _setFadeOut(true);
  }

  const fnSendPasswordResetEmailHandler = async function(){
    const result = window.prompt('가입하신 이메일 주소를 입력해주세요.')
    if(!result) return
    await fnSendPasswordResetEmail(result,_setFadeOut)
    alert('비밀번호 재설정 이메일이 발송되었습니다.')
  }

  return (
    <section className='section-signin'>
      <div className={`dropdown ${_dropdown}`}><CompDropdown _setDropdown={_setDropdown}/></div>
      <h2><img src={require('../../assets/img/login/title-sign-in.png')} alt="" /></h2>
      <form onSubmit={fnSignInHandler}>
        <p className='email-wrap'>
          <input onChange={e=>_setEmail(e.target.value)} value={_email} type="email" placeholder='가입하신 이메일 주소를 입력하세요.' required/>
        </p>
        <p className='password-wrap'>
          <input onChange={e=>_setPassword(e.target.value)} value={_password} type="password" autoComplete='on' placeholder='가입하신 비밀번호를 입력하세요.' required/>
        </p>
        <p className='btn-wrap'>
          <button><img src={require('../../assets/img/login/btn-login.png')} alt="" /></button>
          <button onClick={fnSignInPopupHandler} type='button'><img src={require('../../assets/img/login/btn-google-login.png')} alt="" /></button>
        </p>
        <p className='remember-wrap'>
          <input onChange={e=>_setChecked(e.target.checked)} type="checkbox" id="remember" className='hidden'/>
          <label htmlFor="remember">
            <img src={require('../../assets/img/login/remember-check.png')} alt="" />
            <img src={require('../../assets/img/login/remember-checked.png')} alt="" />
          </label>
        </p>
        <p className='password-email-wrap'>
          <button onClick={fnSendPasswordResetEmailHandler} type='button'><img src={require('../../assets/img/login/password-email.png')} alt="" /></button>
        </p>
      </form>
    </section>
  );
};

export default CompSignIn;
```
</details>
<details>
<summary>auth.js</summary>

```js
/* -------------------로그인------------------- */
export const fnSignin = function(email,password,setFadeOut){
  return new Promise((resolve) => {
    signInWithEmailAndPassword(auth, email, password).then((result) => {
      resolve()
    }).catch((error) => {
      if(error.code==='auth/user-not-found') alert('해당 계정은 없는 계정입니다.')
      if(error.code==='auth/wrong-password') alert('잘못된 비밀번호입니다.')
      setFadeOut(true)
    });
  })
}
/* -------------------구글로그인------------------- */
export const fnGoogleSignin = function(setFadeOut){
  return new Promise((resolve) => {
    signInWithPopup(auth,new GoogleAuthProvider()).then((result) => {
      resolve()
    }).catch((error) => {
      alert(error.message)
      setFadeOut(true)
    });
  })
}
/* -------------------인증 지속성------------------- */
export const fnSetPersistence = function(checked,setFadeOut){
  return new Promise((resolve) => {
    const persistence = (checked)?browserLocalPersistence:browserSessionPersistence
    setPersistence(auth, persistence)
  .then(() => {
    resolve()
  })
  .catch((error) => {
    alert(error.code+':'+error.message)
    setFadeOut(true)
  });
  })
}
/* -------------------비밀번호 재설정 이메일 인증------------------- */
export const fnSendPasswordResetEmail = function(email,setFadeOut){
  return new Promise((resolve) => {
  sendPasswordResetEmail(auth, email).then(() => {
    resolve()
  }).catch((error) => {
    setFadeOut(true)
    if(error.code==='auth/user-not-found') alert('해당 이메일은 없는 계정입니다.')
    if(error.code==='auth/invalid-email') alert('잘못된 이메일 양식입니다.')
    else alert('error ! :'+error.message)
  });
  })
}
```
</details>

### 📷 View
<details>
<summary>Image</summary>

![todo-app-926dd firebaseapp com_signin](https://github.com/donggoong/Front-End/assets/96469635/751ca52d-d73f-47b2-9284-89438d63f3a8)
</details>

## ✔️ 회원가입
- 입력한 Id와 Pw를 Firebase Authentication에 저장
- Img파일을 업로드 했을 경우 Firebase storage에 uid이름의 폴더를 생성하고 파일을 저장
- 이메일 인증을 완료해야 로그인이 가능하도록 설계

### 💻 code
<details>
<summary>CompSignUp.jsx</summary>

```js
import React, { useState } from 'react';
import { auth, fnCreateUser, fnSendEmailVerification, fnSignOut, fnUpdateProfile } from '../../fb/auth';
import { fnUploadFile } from '../../fb/storage';
import { useContext } from 'react';
import { Appcontext } from '../../App';

const CompSignUp = () => {
  const {_setShowLoader,_setFadeOut} = useContext(Appcontext)
  const [_email,_setEmail] = useState('')
  const [_password,_setPassword] = useState('')
  const [_nickName,_setNickName] = useState('')
  const [_photo,_setPhoto] = useState('')
  const [_photoLabel,_setPhotoLabel] = useState('프로필사진을 업로드 해주세요')

  const fnSignUpHandler = async function(e){
    e.preventDefault()
    _setShowLoader(true)
    _setEmail('');_setPassword('');_setNickName('');_setPhoto('');_setPhotoLabel('프로필사진을 업로드 해주세요')
    const signup = window.confirm('회원가입을 하시겠습니까?')
    if(!signup) return
    await fnCreateUser(_email,_password,_setFadeOut)
    const photo = (_photo)?(await fnUploadFile(auth.currentUser.uid, _photo)).outputUrl:'https://firebasestorage.googleapis.com/v0/b/todo-app-926dd.appspot.com/o/common%2Fno-profile.png?alt=media&token=a1ef083b-60ae-4289-9de8-6eccd9e2cde9'
    await fnUpdateProfile(_nickName,photo,_setFadeOut)
    await fnSendEmailVerification(_setFadeOut)
    await fnSignOut(_setFadeOut)
    alert('회원가입이 완료되었습니다\n이메일 인증 후 로그인해주세요.')
    _setFadeOut(true)
  }

  return (
    <section className='section-signup'>
      <h2><img src={require('../../assets/img/register/title-register.png')} alt="" /></h2>
      <form onSubmit={fnSignUpHandler}>
        <p className='email-wrap'>
          <input onChange={e=>_setEmail(e.target.value)} value={_email} type="email" placeholder='사용하실 이메일을 입력하세요.'/>
        </p>
        <p className='password-wrap'>
          <input onChange={e=>_setPassword(e.target.value)} value={_password} type="password" autoComplete='on' placeholder='사용하실 비밀번호를 입력하세요.'/>
        </p>
        <p className='nickname-wrap'>
          <input onChange={e=>_setNickName(e.target.value)} value={_nickName} type="text" placeholder='사용하실 닉네임을 입력하세요.'/>
        </p>
        <p className='photo-wrap'>
          <input onChange={e=>{_setPhoto(e.target.files[0]);(e.target.files[0])&&_setPhotoLabel(e.target.files[0].name);}} id='file' type="file" className='hidden'/>
          <label htmlFor="file">{_photoLabel}</label>
        </p>
        <p className='btn-wrap'>
          <button><img src={require('../../assets/img/register/btn-register.png')} alt="" /></button>
        </p>
      </form>
    </section>
  );
};

export default CompSignUp;
```
</details>
<details>
<summary>firebase</summary>

<blockquote>
<details>
<summary>auth.js</summary>

```js
/* -------------------사용자 등록------------------- */
export const fnCreateUser = function(email,password,setFadeOut){
  return new Promise((resolve) => {
    createUserWithEmailAndPassword(auth, email, password).then((result) => {
      resolve()
    }).catch((error) => {
      if(error.code==='email-already-in-use') alert('이미 등록된 계정입니다.')
      if(error.code==='invalid-email') alert('잘못된 이메일 형식입니다.')
      if(error.code==='weak-password') alert('비밀번호 형식이 잘못 되었습니다.\n(최소 6자리 이상)')
      setFadeOut(true)
    });
  })
}
/* -------------------사용자 정보 업데이트------------------- */
export const fnUpdateProfile = function(displayName,photoURL,setFadeOut){
  return new Promise((resolve) => {
    updateProfile(auth.currentUser, {
      displayName, photoURL
    }).then(() => {
      resolve()
    }).catch((error) => {
      alert(error.message)
      setFadeOut(true)
    });
  })
}
/* -------------------이메일 인증------------------- */
export const fnSendEmailVerification = function(setFadeOut){
  return new Promise((resolve) => {
    sendEmailVerification(auth.currentUser).then(() => {
      resolve()
    }).catch(error=>{
      setFadeOut(true)
    })
  })
} 
```
</details>
<details>
<summary>storage.js</summary>

```js
/* -------------------파일 업로드------------------- */
export const fnUploadFile = function(uid,file){
  return new Promise((resolve) => {
    const filePath = `${uid}/${Date.now()}+${file.name}`
    const storageRef = ref(storage, filePath);
    uploadBytes(storageRef,file).then((snapshot) => {
      getDownloadURL(snapshot.ref).then((outputUrl)=>{
        resolve({
          outputUrl:outputUrl,
          orgUrl:file.name,
          storageUrl: filePath
        })
      }).catch((error)=>{
        console.log('url확인중 오류')
      })//getDownloadURL  then catch
    }).catch((error)=>{
      console.log('업로드중 오류')
    })//uploadBytes then catch
  })
}
```
</details>
</blockquote>
</details>

### 📷 View
<details>
<summary>Image</summary>

![todo_list_signup](https://github.com/donggoong/Front-End/assets/96469635/8f66b6a9-9a9c-49d2-a3ef-ace73bc8173e)
</details>

