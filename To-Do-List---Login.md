# 📌 Login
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
