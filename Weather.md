# 📌 Weather
## ✔️ GoogleMap
- 사용자가 위치정보권한 허용 시 현재 위치를 구글맵에 출력
- 현재 위치나 클릭한 위치의 날씨 데이터를 가져옴

   ### 💻 code
   <details>
   <summary>CompMap.jsx</summary>
   
   ```js
   import React, { useCallback, useContext, useLayoutEffect, useState } from 'react';
   import { Appcontext } from '../../App';
   import { fnGetAddress, fnInitMap } from '../../js/map';
   import { fnGetWeatherData } from '../../js/weather';
   import CompLoader from '../compLoader/CompLoader';
   
   const CompMap = () => {
     const {_latLng,_setAddressKo,_setAddressEn,_setWeatherData} = useContext(Appcontext)
     const [_isActive,_setIsActive] = useState(false)
   
     const fnMapClickHandler = useCallback(async function(latLngObj){
       _setAddressKo(await fnGetAddress(latLngObj,'ko'))
       _setAddressEn(await fnGetAddress(latLngObj,'en'))
       _setWeatherData(await fnGetWeatherData(latLngObj))
       _setIsActive(false)
       document.querySelector('.app-inner').scrollTo({top:0,behavior:'smooth'});
       document.querySelector('.comp-hourly .section-inner').scrollTo({left:0,behavior:'smooth'})
     },[_setAddressKo,_setAddressEn,_setWeatherData])
   
     useLayoutEffect(()=>{
       _latLng && fnInitMap(_latLng,fnMapClickHandler)
     },[_latLng,fnMapClickHandler])
   
     return (
       <section className={`comp-map ${_isActive&& 'active'}`}>
         <div className="btns">
           <button onClick={()=>_setIsActive(true)}><i className='fas fa-map-location-dot'></i></button>
           <button onClick={()=>_setIsActive(false)}><i className='fas fa-x'></i></button>
         </div>
         <div className="section-inner">
         {_latLng?<div id='map'></div>:<CompLoader/>}
         </div>
       </section>
     );
   };
   
   export default CompMap;
   ```
   </details>
   <details>
   <summary>js</summary>
   
   <blockquote>
   <details>
   <summary>map.js</summary>
   
   ```js
   /* 현재위치 정보를 리턴해주는 함수 */
   export const fnGetLatLng = function(){
     return new Promise((resolve, reject) => {
       navigator.geolocation.getCurrentPosition(
         (location)=>{//success
           resolve(
             {
               lat:location.coords.latitude,
               lng:location.coords.longitude
             }
           )
         }
         ,(error)=>{//failed
           alert(`Error Code : ${error.code} \nError Message : ${error.message}`)//throw new Error('Location error')
           reject(new Error(`Code : ${error.code} message : ${error.message}`))
         })
     })
   }
   
   /* 위경도를 받아서 구글맵을 출력하는 함수 */
   export const fnInitMap = function(latLngObj, fn){
     const {lat, lng} = latLngObj
     let map = new window.google.maps.Map(document.getElementById("map"), {
       center: { lat : lat, lng : lng },
       zoom: 8,
       styles: mapStyle,
       myLocationButtonEnabled: true
     }); //map
     let center = { lat : lat, lng : lng };
     let marker = new window.google.maps.Marker({ position: center, map: map });
     map.addListener("click",async e => {
       const weatherRenewal = window.confirm('해당위치로 날씨정보를 갱신하시겠습니까?')
       if(weatherRenewal){
         let lat = e.latLng.lat()
         let lng = e.latLng.lng()
         marker.setPosition(e.latLng)
         fn({lat,lng})//클릭한 위치의 위경도를 받아서 주소와 날씨정보 갱신
       }
     }); //click
   }
   
   /* 위경도를 받아서 주소를 반환하는 함수 */
   export const fnGetAddress = function(latLngObj, language){
     return new Promise((resolve) => {
       const geocoder = new window.google.maps.Geocoder();
       let address
       geocoder.geocode({ location: latLngObj, 'language' : language}, function (results, status) {
         try{
           address =`[ ${results[3].formatted_address} ]`
         }
         catch{
           address = language==='ko'? `"해당 위치의 주소는 존재하지 않습니다."`:`"Failed to get address Information for that location"`
         }
         resolve(address)
       });
     })
   }
   
   const mapStyle = [
     {"featureType": "administrative","elementType": "labels.text.fill","stylers": [{"color": "#6195a0"}]},
     {"featureType": "administrative.province","elementType": "geometry.stroke","stylers": [{"visibility": "off"}]},
     {"featureType": "landscape","elementType": "geometry","stylers": [{"lightness": "0"},{"saturation": "0"},{"color": "#f5f5f2"},{"gamma": "1"}]},
     {"featureType": "landscape.man_made","elementType": "all","stylers": [{"lightness": "-3"},{"gamma": "1.00"}]},
     {"featureType": "landscape.natural.terrain","elementType": "all","stylers": [{"visibility": "off"}]},
     {"featureType": "poi","elementType": "all","stylers": [{"visibility": "off"}]},{"featureType": "poi.park","elementType": "geometry.fill","stylers": [{"color": "#bae5ce"},{"visibility": "on"}]},
     {"featureType": "road","elementType": "all","stylers": [{"saturation": -100},{"lightness": 45},{"visibility": "simplified"}]},
     {"featureType": "road.highway","elementType": "all","stylers": [{"visibility": "simplified"}]},
     {"featureType": "road.highway","elementType": "geometry.fill","stylers": [{"color": "#fac9a9"},{"visibility": "simplified"}]},
     {"featureType": "road.highway","elementType": "labels.text","stylers": [{"color": "#4e4e4e"}]},
     {"featureType": "road.arterial","elementType": "labels.text.fill","stylers": [{"color": "#787878"}]},
     {"featureType": "road.arterial","elementType": "labels.icon","stylers": [{"visibility": "off"}]},
     {"featureType": "transit","elementType": "all","stylers": [{"visibility": "simplified"}]},
     {"featureType": "transit.station.airport","elementType": "labels.icon","stylers": [{"hue": "#0a00ff"},{"saturation": "-77"},{"gamma": "0.57"},{"lightness": "0"}]},
     {"featureType": "transit.station.rail","elementType": "labels.text.fill","stylers": [{"color": "#43321e"}]},
     {"featureType": "transit.station.rail","elementType": "labels.icon","stylers": [{"hue": "#ff6c00"},{"lightness": "4"},{"gamma": "0.75"},{"saturation": "-68"}]},
     {"featureType": "water","elementType": "all","stylers": [{"color": "#eaf6f8"},{"visibility": "on"}]},
     {"featureType": "water","elementType": "geometry.fill","stylers": [{"color": "#c7eced"}]},
     {"featureType": "water","elementType": "labels.text.fill","stylers": [{"lightness": "-49"},{"saturation": "-53"},{"gamma": "0.79"}]}
   ]
   ```
   </details>
   <details>
   <summary>weather.js</summary>
   
   ```js
   import moment from "moment-timezone"
   import { codeEnArr, codeKrArr } from "./conditionCode"
   
   export const fnGetWeatherData = function(latLngObj){
     return new Promise((resolve) => {
       const {lat, lng} = latLngObj
       const url = `https://api.openweathermap.org/data/3.0/onecall?lat=${lat}&lon=${lng}&appid=${process.env.REACT_APP_OPEN_WHATHER_API_KEY}`
       fetch(url)
         .then(data=>{
           resolve(data.json())
         })
         .catch(()=>
           alert('날씨 정보를 다운로드 중 오류가 발생했습니다.')
         )
     })
   }
   /* 날씨 정보를 가공해서 리턴하는 함수 */ 
   export const fnSetWeatherInfo = function(weatherDataObj, timezone){
     const temp = typeof(weatherDataObj.temp)==='object'?(weatherDataObj.temp.day - 273.15).toFixed(1):(weatherDataObj.temp - 273.15).toFixed(1)
     const tempMin = (typeof(weatherDataObj.temp)==='object')&&(weatherDataObj.temp.min - 273.15).toFixed(1)
     const tempMax = (typeof(weatherDataObj.temp)==='object')&&(weatherDataObj.temp.max - 273.15).toFixed(1)
     const tempMorn = (typeof(weatherDataObj.temp)==='object')&&(weatherDataObj.temp.morn - 273.15).toFixed(1)
     const tempNight = (typeof(weatherDataObj.temp)==='object')&&(weatherDataObj.temp.night - 273.15).toFixed(1)
     const weatherImg = weatherDataObj.weather[0].main
     const weatherIcon = weatherDataObj.weather[0].icon
     const desc = codeKrArr[codeEnArr.indexOf( weatherDataObj.weather[0].description)]
     const windDeg = weatherDataObj.wind_deg
     const windSpeed = weatherDataObj.wind_speed
     const humidity = weatherDataObj.humidity
     const uvi = weatherDataObj.uvi
     const pressure = weatherDataObj.pressure
     const clouds = weatherDataObj.clouds
     let uviDesc
     if(uvi <= 3) uviDesc = '낮음'
     else if(uvi>3&&uvi<=6) uviDesc = '보통'
     else if(uvi>6&&uvi<=8) uviDesc = '높음'
     else if(uvi>8&&uvi<=11) uviDesc = '매우 높음'
     else uviDesc = '위험'
     const rain = (weatherDataObj.rain)?((typeof(weatherDataObj.rain)==='number')?weatherDataObj.rain:weatherDataObj.rain['1h']):0
     const snow = (weatherDataObj.snow)?(typeof(weatherDataObj.snow)==='number'?weatherDataObj.snow:weatherDataObj.snow['1h']):0
     const sunrise = weatherDataObj.sunrise?moment(weatherDataObj.sunrise*1000).tz(timezone).format('A hh:mm:ss'):'--:--:--' 
     const sunset = weatherDataObj.sunset?moment(weatherDataObj.sunset*1000).tz(timezone).format('A hh:mm:ss'):'--:--:--'
     const dayArr = ['일','월','화','수','목','금','토']
     const day = dayArr[moment(weatherDataObj.dt*1000).tz(timezone).day()]
     const date = moment(weatherDataObj.dt*1000).tz(timezone).format(`YYYY년 M월 DD일 ${day}`) 
     const mmdd = moment(weatherDataObj.dt*1000).tz(timezone).format('M월 D일') 
     const time = moment(weatherDataObj.dt*1000).tz(timezone).format('hh:mm:ss') 
     const hh = moment(weatherDataObj.dt*1000).tz(timezone).format('D일 HH시') 
     const apm = moment(weatherDataObj.dt*1000).tz(timezone).format('A') 
     return { temp, tempMin, tempMax, tempMorn, tempNight, weatherImg, desc, weatherIcon, windDeg, windSpeed, humidity, uvi, uviDesc, pressure, clouds, rain, snow, sunrise,sunset, date, time, hh, apm, mmdd, day}
   }
   
   export const fnGetDashoffset = function(weatherData){
     let ratio
     let distance
     let display = 'block'
     if(weatherData.current.sunrise&&weatherData.current.sunset){
       ratio = 1 - (weatherData.current.dt - weatherData.current.sunrise)/ (weatherData.current.sunset - weatherData.current.sunrise)
       distance = (weatherData.current.dt - weatherData.current.sunrise)/ (weatherData.current.sunset - weatherData.current.sunrise) * 100
       if(ratio<0) ratio = 0
       if(ratio>1) ratio = 1
     }
     else{
       display='none'
     }
     return {ratio, distance, display}
   }
   ```
   </details>
   </blockquote>
   </details>

## ✔️ 현재 날씨 정보
- 받아온 날씨 데이터의 Current값을 가공하여 현재 날씨 정보를 알아냄
- strokeDashoffset, offsetDistance 속성으로 SVG에 애니메이션 효과

   ### 💻 code
   <details>
   <summary>CompCurrent</summary>
   
   <blockquote>
   <details>
   <summary>CompCurrent.jsx</summary>
   
   ```js
   import React, { useContext } from 'react';
   import { Appcontext } from '../../App';
   import CompLoader from '../compLoader/CompLoader';
   import CompCurrentOutput from './CompCurrentOutput';
   
   const CompCurrent = () => {
     const {_weatherData} = useContext(Appcontext)
     return (
       <section className='comp-current'>
         <div className="section-inner">
         {_weatherData?<CompCurrentOutput/>:<CompLoader/>}
         </div>
       </section>
     );
   };
   
   export default CompCurrent;
   ```
   </details>
   <details>
   <summary>CompCurrentOutput.jsx</summary>
   
   ```js
   import React, { useContext } from "react";
   import { Appcontext } from "../../App";
   import { fnSetWeatherInfo } from "../../js/weather";
   import CompSvg from "./CompSvg";
   
   const CompCurrentOutput = () => {
     const { fnAppInit,_weatherData, _addressKo, _addressEn } = useContext(Appcontext);
     const {temp,weatherImg,weatherIcon,desc,windDeg,windSpeed,humidity,uv,uviDesc,rain,snow,sunrise,sunset,date,time, apm} = fnSetWeatherInfo(_weatherData.current, _weatherData.timezone);
     const fnResetHandler = function(){
       const represh = window.confirm('현재위치로 날씨정보를 갱신하시겠습니까?')
       if(represh) fnAppInit()
     }
     return (
       <div className="current-output" style={{backgroundImage: `url(${process.env.PUBLIC_URL}/img/weather/${weatherImg}.jpg)`,}}>
         <button className="reload" onClick={fnResetHandler}><i className="fa-solid fa-arrows-rotate"></i></button>
         <address>
           <span> {_addressKo} {_addressEn} </span>
           <span> {_addressKo} {_addressEn} </span>
         </address>
         <div className="circle-container">
           <div className="sunset">
             <CompSvg currentData={_weatherData.current} />
             <time className="risetime">{sunrise}</time>
             <time className="settime">{sunset}</time>
           </div>
           <div className="circle-container-inner">
             <p className="temp">
               <em>
                 {temp}
                 <sup>&#176;C</sup>
               </em>
               <img
                 src={`${process.env.PUBLIC_URL}/img/icons/${weatherIcon}.gif`} alt=""/>
               <span>
                 <i>FEEL</i>
                 <b>
                   23<sup>&#176;C</sup>
                 </b>
               </span>
             </p>
             <p className="desc">"{desc}"</p>
             <p className="etc">
               <span className="wind">
                 <i
                   style={{ transform: `rotate(${windDeg - 45}deg)` }}
                   className="fa-solid fa-location-arrow"
                 ></i>
                 <i className="fa-solid fa-wind"></i>
                 <b>{windSpeed}</b>
                 <small>M/s</small>
               </span>
               <span className="humidity">
                 <i className="fa-solid fa-droplet"></i>
                 <b>{humidity}</b>
                 <small>%</small>
               </span>
               <span className="uv">
                 <i className="fa-solid fa-fire-flame-curved"></i>
                 <b>{uv}</b>
                 <small>{uviDesc}</small>
               </span>
               {(rain!==0)&&<span className="rain">
                 <i className="fa-solid fa-umbrella"></i>
                 <b>{rain}</b>
                 <small>mm</small>
               </span>}
               {(snow!==0)&&<span className="snow">
                 <i className="fa-solid fa-snowflake"></i>
                 <b>{snow}</b>
                 <small>mm</small>
               </span>}
             </p>
             <p className="time-date">
               <time className="time"><small>{apm}</small> {time}</time>
               <time className="date">{date}</time>
             </p>
             <figure>
               <img src={`${process.env.PUBLIC_URL}/img/main/sunset.png`} alt="" />
               <img src={`${process.env.PUBLIC_URL}/img/main/sunset.png`} alt="" />
             </figure>
           </div>
         </div>
       </div>
     );
   };
   
   export default CompCurrentOutput;
   ```
   </details>
   <details>
   <summary>CompSvg.jsx</summary>
   
   ```js
   import React from 'react';
   
   const CompSvg = ({currentData}) => {
     const {sunrise,sunset,dt} = currentData
     const fnGetDashoffset = function(){
       let ratio
       let distance
       let display = 'block'
       if(sunrise&&sunset){
         ratio = 1 - (dt - sunrise)/ (sunset - sunrise)
         distance = (dt - sunrise)/ (sunset - sunrise) * 100
         if(ratio<0) ratio = 0
         if(ratio>1) ratio = 1
       }
       else{
         display='none'
       }
       return {ratio ,distance,display}
     }
     const {ratio,distance,display} = fnGetDashoffset()
     return (
       <svg viewBox="0 0 400 200">
         <path className="line" d="M25,200c0-96.65,78.35-175,175-175s175,78.35,175,175" />
         <path style={{strokeDashoffset:`${ratio}`,display:`${display}`}} pathLength={1} className="dash" d="M25,200c0-96.65,78.35-175,175-175s175,78.35,175,175" />
         <path style={{offsetDistance:`${distance}%`,display:`${display}`}} className="sun" d="M0-18.77c-10.37,0-18.77,8.41-18.77,18.77S-10.37,18.77,0,18.77S18.77,10.37,18.77,0S10.37-18.77,0-18.77z
           M0-20.03c1.04,0,1.88-0.84,1.88-1.88v-6.26c0-1.04-0.84-1.88-1.88-1.88s-1.88,0.84-1.88,1.88v6.26C-1.88-20.87-1.04-20.03,0-20.03
           z M-12.58-18.03c0.35,0.6,0.98,0.94,1.63,0.94c0.32,0,0.64-0.08,0.94-0.25c0.9-0.52,1.21-1.67,0.69-2.56l-3.13-5.42
           c-0.52-0.9-1.67-1.21-2.56-0.69c-0.9,0.52-1.21,1.67-0.69,2.56L-12.58-18.03z M-25.33-12.46l5.42,3.13
           c0.3,0.17,0.62,0.25,0.94,0.25c0.65,0,1.28-0.34,1.63-0.94c0.52-0.9,0.21-2.05-0.69-2.56l-5.42-3.13c-0.9-0.52-2.05-0.21-2.56,0.69
           C-26.53-14.12-26.23-12.97-25.33-12.46z M-20.03,0c0-1.04-0.84-1.88-1.88-1.88h-6.26c-1.04,0-1.88,0.84-1.88,1.88
           s0.84,1.88,1.88,1.88h6.26C-20.87,1.88-20.03,1.04-20.03,0z M-19.91,9.33l-5.42,3.13c-0.9,0.52-1.21,1.67-0.69,2.56
           c0.35,0.6,0.98,0.94,1.63,0.94c0.32,0,0.64-0.08,0.94-0.25l5.42-3.13c0.9-0.52,1.21-1.67,0.69-2.56
           C-17.86,9.12-19.01,8.81-19.91,9.33z M-10.01,17.34c-0.9-0.52-2.05-0.21-2.56,0.69l-3.13,5.42c-0.52,0.9-0.21,2.05,0.69,2.56
           c0.3,0.17,0.62,0.25,0.94,0.25c0.65,0,1.28-0.34,1.63-0.94l3.13-5.42C-8.81,19.01-9.12,17.86-10.01,17.34z M0,20.03
           c-1.04,0-1.88,0.84-1.88,1.88v6.26c0,1.04,0.84,1.88,1.88,1.88s1.88-0.84,1.88-1.88V21.9C1.88,20.87,1.04,20.03,0,20.03z
           M12.58,18.03c-0.52-0.9-1.67-1.21-2.56-0.69c-0.9,0.52-1.21,1.67-0.69,2.56l3.13,5.42c0.35,0.6,0.98,0.94,1.63,0.94
           c0.32,0,0.64-0.08,0.94-0.25c0.9-0.52,1.21-1.67,0.69-2.56L12.58,18.03z M25.33,12.46l-5.42-3.13c-0.9-0.52-2.05-0.21-2.56,0.69
           c-0.52,0.9-0.21,2.05,0.69,2.56l5.42,3.13c0.3,0.17,0.62,0.25,0.94,0.25c0.65,0,1.28-0.34,1.63-0.94
           C26.53,14.12,26.23,12.97,25.33,12.46z M28.16-1.88H21.9c-1.04,0-1.88,0.84-1.88,1.88s0.84,1.88,1.88,1.88h6.26
           c1.04,0,1.88-0.84,1.88-1.88S29.2-1.88,28.16-1.88z M18.97-9.07c0.32,0,0.64-0.08,0.94-0.25l5.42-3.13
           c0.9-0.52,1.21-1.67,0.69-2.56c-0.52-0.9-1.67-1.21-2.56-0.69l-5.42,3.13c-0.9,0.52-1.21,1.67-0.69,2.56
           C17.69-9.41,18.32-9.07,18.97-9.07z M10.01-17.34c0.3,0.17,0.62,0.25,0.94,0.25c0.65,0,1.28-0.34,1.63-0.94l3.13-5.42
           c0.52-0.9,0.21-2.05-0.69-2.56c-0.9-0.52-2.05-0.21-2.56,0.69l-3.13,5.42C8.81-19.01,9.12-17.86,10.01-17.34z" />
           <defs>
             <linearGradient id="gradient" x1="0%" y1="0%">
               <stop offset="0%" stopColor="#ffb829" />
               <stop offset="34%" stopColor="#f98a2c" />
               <stop offset="58%" stopColor="#ed5b45" />
               <stop offset="76%" stopColor="#b64262" />
               <stop offset="92%" stopColor="#633663" />
               <stop offset="100%" stopColor="#402852" />
             </linearGradient>
           </defs>
       </svg>
     );
   };
   
   export default CompSvg;
   ```
   </details>
   </blockquote>
   </details>

## ✔️ 시간별 날씨 정보
- 받아온 날씨 데이터의 Hourly값을 가공하여 시간별 날씨 정보를 알아냄
- Chart 플러그인을 이용하여 차트 그래프 구현

   ### 💻 code
   <details>
   <summary>CompHourly</summary>
   
   <blockquote>
   <details>
   <summary>CompHourly.jsx</summary>
   
   ```js
   import React, { useContext } from 'react';
   import { Appcontext } from '../../App';
   import CompLoader from '../compLoader/CompLoader';
   import CompHourlyItem from './CompHourlyItem';
   import 'chart.js/auto';
   import { Chart } from 'react-chartjs-2';
   import ChartDataLabels from 'chartjs-plugin-datalabels';
   
   const CompHourly = () => {
     const {_weatherData} = useContext(Appcontext)
     let hourlyData
     let chartTempArr // chartData datasets data 값
     let chartData // chart엘리먼트 chartData속성값
     let chartOptions // chart엘리먼트 options속성값
     if(_weatherData){
       hourlyData = _weatherData && _weatherData.hourly
       chartTempArr = hourlyData.map(v=>parseFloat((v.temp-273.15).toFixed(1)))
       let chartTempMax = Math.max.apply(null, chartTempArr) + 1
       let chartTempMin = Math.min.apply(null, chartTempArr) 
       chartData = {
         labels:new Array(48).fill(''),
         datasets: [
           {
           label: 'myGraph',
           data: chartTempArr,
           borderWidth: 1,
           fill: false,
           borderColor: '#4378a3',
           tension: 0,
           }
         ]
       }
       chartOptions = {
         scales: {
           x: {
             display: true,
           },
           y: {
             display: true,
             beginAtZero: true,
             min: chartTempMin,
             max: chartTempMax,
             stepSize: 10,
             border:{
               display:false,
               color:'#4378a3',//왼쪽기준선 색상
               width:1,//왼쪽기준선
               dash:[2,2]//수평선
             },
             grid: {
               color: 'rgba(255,255,255,0.2)',  //수평선 생상    
             },
             ticks: {//그래프 수치
               display: true,
             },
           },
         },
         plugins: {
           legend: {
             display: false,//수정
             position: 'top',
             labels: {
               color: '#FFF'
             }
           },//legend
           datalabels: {
             display: true,
             color: "#000",
             align: 'top',
           },
         },//plguins
         responsive: true,
         maintainAspectRatio: false,
       }
     }
     return (
       <section className='comp-hourly'>
         <div className="section-inner">
           <h2>Hourly 48</h2>
           {_weatherData?
           <div className="wrap">
             <ul>
               {hourlyData.map(v=><CompHourlyItem key={v.dt} data={v}/>)}
             </ul>
             <div className="chart-wrap">
             {  <Chart type='line' data={chartData} options={chartOptions} plugins={[ChartDataLabels]} />}
             </div>
           </div>
           :<CompLoader/>}
         </div>
       </section>
     );
   };
   
   export default CompHourly;
   ```
   </details>
   <details>
   <summary>CompHourlyItem.jsx</summary>
   
   ```js
   import React, { useContext } from 'react';
   import { fnSetWeatherInfo } from '../../js/weather';
   import { Appcontext } from '../../App';
   
   const CompHourlyItem = ({data}) => {
     const {_weatherData} = useContext(Appcontext)
     const {weatherIcon, rain, snow, hh} = fnSetWeatherInfo(data,_weatherData.timezone)
     return (
       <li>
         <p>
           <img src={`${process.env.PUBLIC_URL}/img/icons/${weatherIcon}.gif`} alt="" />
         </p>
         <p>
           {hh}
         </p>
         <p>
           {
             (rain!==0)&&<span><i className='fas fa-umbrella'></i>{rain}</span>
           }
           {
             (snow!==0)&&<span><i className='fas fa-snowflake'></i>{snow}</span>
           }
         </p>
       </li>
     );
   };
   
   export default CompHourlyItem;
   ```
   </details>
   
   </blockquote>
   </details>

## ✔️ 일별 날씨 정보
- 받아온 날씨 데이터의 Daily값을 가공하여 일별 날씨 정보를 알아냄
- jQuery로 슬라이드 모션을 구현

   ### 💻 code
   <details>
   <summary>CompDaily</summary>
   
   <blockquote>
   <details>
   <summary>CompDaily.jsx</summary>
   
   ```js
   import React, { useContext } from 'react';
   import { Appcontext } from '../../App';
   import CompLoader from '../compLoader/CompLoader';
   import CompDailyItem from './CompDailyItem';
   const CompDaily = () => {
   const {_weatherData} = useContext(Appcontext)
     return (
       
       <section className='comp-daily'>
         <div className="section-inner">
           <h2>Daily 8</h2>
           <ul>
             {
               _weatherData?_weatherData.daily.map(v=><CompDailyItem key={v.dt} data={v} timezone={_weatherData.timezone}/>):<CompLoader/>
             }
           </ul>
         </div>
       </section>
     );
   };
   
   export default CompDaily;
   ```
   </details>
   <details>
   <summary>CompDailyItem.jsx</summary>
   
   ```js
   import React from "react";
   import { fnSetWeatherInfo } from "../../js/weather";
   import $ from 'jquery';
   const CompDailyItem = ({ data, timezone }) => {
     const {temp,tempMin,tempMax,day,mmdd,desc,weatherIcon,rain,snow,uvi,uviDesc,humidity,pressure,clouds,windDeg, windSpeed,} = fnSetWeatherInfo(data, timezone);
   
     const fnAccordian = function(e){
       e.preventDefault()
       $('.comp-daily li .detail').stop().slideUp()
       $(e.currentTarget).siblings('.detail').stop().slideToggle()
       $('.comp-daily li a').not(e.currentTarget).removeClass('active')
       $(e.currentTarget).toggleClass('active')
     }
     return (
       <li>
         <a href="#" onClick={fnAccordian}>
           <p className="date">
             <span>
               <i className="fa-solid fa-calendar-check"></i> {mmdd} ({day})
             </span>
             <span className="desc">{desc}</span>
           </p>
           <p className="info">
             <img
               src={`${process.env.PUBLIC_URL}/img/icons/${weatherIcon}.gif`}
               alt=""
             />
             <span className="temp">
               <i className="fas fa-temperature-half"></i>
               <em>
                 {tempMin} / {tempMax}
                 <sup>&#176;c</sup>
               </em>
             </span>
             {rain !== 0 && (
               <span className="rain">
                 <i className="fa-solid fa-umbrella"></i>
                 <em>{rain}mm</em>
               </span>
             )}
             {snow !== 0 && (
               <span className="snow">
                 <i className="fas fa-snowflake"></i>
                 <em>{snow}mm</em>
               </span>
             )}
           </p>
           <i className="fas fa-square-caret-down"></i>
         </a>
         <div className="detail">
           <p>
             <span className="temp">
               <i className="fas fa-temperature-high"></i>
               <b>체감온도</b>
               <em>
                 {temp}
                 <small>&#176;c</small>
               </em>
             </span>
           </p>
           <p>
             <span className="humidity">
               <i className="fas fa-circle-arrow-up"></i>
               <b>풍향</b>
               <em>
                 {windDeg}
                 <small>&#176;</small>
               </em>
             </span>
             <span className="humidity">
               <i className="fas fa-wind"></i>
               <b>풍속</b>
               <em>
                 {windSpeed}
                 <small>m/s</small>
               </em>
             </span>
           </p>
           <p>
             <span className="humidity">
               <i className="fas fa-cloud"></i>
               <b>구름량</b>
               <em>
                 {clouds}
                 <small>%</small>
               </em>
             </span>
           </p>
           <p>
             <span className="humidity">
               <i className="fas fa-droplet"></i>
               <b>습도</b>
               <em>
                 {humidity}
                 <small>hPa</small>
               </em>
             </span>
           </p>
           <p>
             <span className="humidity">
               <i className="fa-solid fa-arrows-to-dot"></i>
               <b>기압</b>
               <em>
                 {pressure}
                 <small>hPa</small>
               </em>
             </span>
           </p>
           <p>
             <span className="uv">
               <i className="fas fa-sun"></i>
               <b>자외선</b>
               <em>{uvi}<small>({uviDesc})</small></em>
             </span>
           </p>
         </div>
       </li>
     );
   };
   
   export default CompDailyItem;
   ```
   </details>
   </blockquote>
   </details>

## 📷 View
<details>
<summary>Image</summary>

![weather](https://github.com/donggoong/Front-End/assets/96469635/74f4d86d-f7f1-4d7a-8efe-c8517a0696ee)
</details>