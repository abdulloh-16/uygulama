[banka.js](https://github.com/user-attachments/files/27899856/banka.js)


// let kulaniciadi ="hd"
// let sifre =2010
// let bakiye =15000
// let abdulahiban =132



// let kulaniciadisorgu = +prompt("kulanici adinizi girin")
// let sifresorgu = ("sifreniz girin")

// if (kulaniciadisorgu== kulaniciadi && sifresorgu == sifre){
//     let tercih = prompt("hosgeldiniz ne yapmak istersiniz?: \n 1-paracek \n 2- parayatir \n 3-bakiyesorgula \n 4-hvale \n5-kredi")
//     if (tercih=="paracek"){
//         let paracekmiktar=prompt("guncel bakiyeniz"+bakiye+", ne kadar cekmek istersinz?")
//         if (paracekmiktar<= bakiye&&paracekmiktar>0) {
//         bakiye-=paracekmiktar
//         console.log("par cekme işleminiz tamamlandi. cekilen tutear:"+paracekmiktar+", kalan bakiye"+bakiye)
//     } else {
//         console.log("eksik veya hatali tutar")
//     }
//     }
    
//      else if (tercih=="parayatir"){
//         let parayatirmiktar=+prompt("guncel bakiyeniz"+bakiye+", ne kadar yatirmak istersinz?")
//         if (parayatirmiktar>0) {
//         bakiye+=parayatirmiktar
//         console.log("para yatirma  işleminiz tamamlandi. yatirilan tutear:"+parayatirmiktar+", guncel bakiye"+bakiye)
//     } else {
//         console.log("eksik veya hatali tutar")
//     }
//     }
    
//   else if (tercih=="bakiyesorgula"){
//       console.log("guncel bakiyeniz:"+bakiye)
//     }
//     else if (tercih=="havale") {
//   let ibankontrol=+prompt ("iban numarasi girin")
//   if (ibankontrol==132){
//     let gonderilentutar= prompt("abdulahin hesabina nekadar gondermek istersiniz?")
//     if (gonderilentutar<=bakiye&&gonderilentutar>0){
//         console.log("para gonderme tamamlandi.gonderilen tutar:"+gonderilentutar+"guncel bakiye"+bakiye)
//     }else{
//         console.log("eksik veya hatali tutar")
//     }
//   }else {
//         console.log("yanliş iban")
//     }
//   }
// }else if (tercih=="kredi"){
//     let kreditutar = +prompt("ne kadar kredi çekmek istersiniz?")
//     if(kreditutar>0)
// let kreditutarodenecektutar = kreditutar*.18 + kreditutar
//   let  kreditutaraysayisi = prompt("istediğiniz kredi,"+kreditutar+",geri odenecek:"+kreditutarodenecektutar+"\n kaç ayda odemek istersiniz")    
//   let krediaylik = prompt("istenilen ay sayisi:"+kreditutaraysayisi+"aylik odemen gereken tutar"+kreditutarodenecektutar/kreditutarodenecek)
// if (krediaylik== "evet"){
//     bakiye+=kreditutar
//     console.log("rkredi işleminiz onaylandi ")
// }
        
// }


// let rendom = Math.random()
// console.log (rendom)


// let min=25
// let max=50

// let randomsayi =Math.floor(Math.random()*(max=min+2)) +min
// console.log(randomsayi)

// let  sinif = ['aziz','ali','ahmet','abdulloh','mahmut']

// let rastgelekisi = Math.floor(Math.random()* sinif.length)
// let rastgelekisigoster = sinif[rastgelekisi]
// console.log (rastgelekisigoster)


// Math.round() fonksuyonu bir ondelik sayiyi en yakin tam sayiya yuvarlr
// console.log (Math.round(2.3))

// Math.ceil() fonksuyonu verilen sayiyi yukariye goğru en yakin tam sayiya yuvarlar

// console.log(Math.ceil(4.2))

// let mesajigoster = () => {
//     console.log("merhaba")
// };
// setTimeout(mesajigoster,2000)


// let sayac=0
// let mesajigonder =() => {
//     sayac++
//     console.log(sayac)
//     if (sayac ==1000){
//         clearInterval(Intervaldongu)
//     }
// }

// let Intervaldongu = setInterval(mesajigonder,10)

// for (let i=0;i<10000;i++){
//     console.log(i)
// }

// let renkler = ["kirmizi","beyaz","yesil","siyah"]

// for(i=0;i<renkler.length;i++){
//     console.log(renkler[i])
// }

 let kulanicilar =[
    {
        ad:"abdulloh",
soyad:"dovud"
    },
    {
        ad:"muhamet",
soyad:"ulu"
    },
    {
        ad:"hasan",
soyad:"dovud"
    },
 ]
for(let i=0;i<kulanicilar.length;İ++){
    console.log(kulanicilar[i])
}
for(let i=0;i<kulanicilar.length;İ++){
    console.log(kulanicilar[i].ad)
}
















