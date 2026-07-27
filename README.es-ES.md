<h3 align="center" style="margin: 30px 0 35px;">Componente de Vue para generar pósteres de certificados</h3>

<p align="center">
    <img src="https://img.shields.io/npm/v/vue-cert-poster.svg" alt="npm version" />
    <img src="https://img.shields.io/bundlephobia/minzip/vue-cert-poster.svg" alt="Build Status" />
    <img src="https://img.shields.io/github/license/1014156094/vue-cert-poster" alt="Build Status" />
    <img src="https://img.shields.io/github/forks/1014156094/vue-cert-poster" alt="Build Status" />
    <img src="https://img.shields.io/github/issues/1014156094/vue-cert-poster" alt="Build Status" />
    <img src="https://img.shields.io/github/stars/1014156094/vue-cert-poster" alt="Build Status" />
</p>

---

## Efecto Final
![image](https://github.com/1014156094/vue-cert-poster/blob/master/public/result.png?raw=true)


## Características
- Efecto consistente entre `PC` y dispositivos móviles

## Uso
1. Instalación

``` bash
npm i -S vue-cert-poster
```

2. Importar componente

``` bash
import CertPoster from 'vue-cert-poster'

Vue.use(CertPoster)
```

3. Ejemplo de llamada

``` bash
<template>
  <div id="app">
    <button @click="onCreate">
      Generar póster de certificado
    </button>

    <img
      :src="posterUrl"
      width="100%"
    >
  </div>
</template>

<script>
export default {
  data() {
    return {
      posterUrl: '',
      certDetail: {
          title: 'Premio al Empleado del Mes', // Título del certificado
          background:
            'http://cdn.towinos.com/committee/cert/style/2/edit/20200407103146-2142379266903-cert-default-background.png?imageView2/2/w/1920', // Fondo del certificado
          stamp:
            'http://cdn.towinos.com/committee/cert/style/2/edit/20200407023952-367736050162-c4cd5f047be86d3f1545fcf2defe5b09.png?imageView2/2/w/1920', // Sello del certificado
          greet: 'Estimado compañero Xiao Qi', // Saludo
          content:
            'Durante diciembre de 2020, por su arduo trabajo, capacidad destacada y desempeño excelente, ha sido nombrado "Mejor Empleado". Se extiende el presente certificado como incentivo.', // Contenido del certificado
          signature: 'Tecnología Shenzhen Ltda.↵12 de diciembre de 2020', // Firma del certificado
          number: 'SHEN-ZHEN-20200415' // Número de certificado
      }
    }
  },

  methods: {
    onCreate() {
      this.$certPoster({
        certTitle: this.certDetail.title,
        certBackground: this.certDetail.background,
        certStamp: this.certDetail.stamp,
        certContent: this.certDetail.content,
        certSignature: this.certDetail.signature,
        certNumber: this.certDetail.number,
        width: '600px',
        height: '460px'
      }).then(posterUrl => {
        // Generación exitosa
        this.posterUrl = posterUrl // Dirección base64 del póster
      }).catch(()=>{
        // Error en la generación
      })
    }
  }
}
</script>
```
O bien
```
<template>
  <div id="app">
    <button @click="onCreate">
      Generar póster de certificado
    </button>

    <img
      :src="posterUrl"
    >

    <cert-poster
      ref="certPoster" 
      width="600px"
      height="460px"
      :cert-title="certDetail.title"
      :cert-background="certDetail.background"
      :cert-stamp="certDetail.stamp"
      :cert-content="certDetail.content"
      :cert-signature="certDetail.signature"
      :cert-number="certDetail.number"
      @success="onSuccess"
    />
  </div>
</template>

<script>
export default {
  name: 'App',
  
  data() {
    return {
      posterUrl: '',
      certDetail: {
          title: 'Premio al Empleado del Mes', // Título del certificado
          background:
            'http://cdn.towinos.com/committee/cert/style/2/edit/20200407103146-2142379266903-cert-default-background.png?imageView2/2/w/1920', // Fondo del certificado
          stamp:
            'http://cdn.towinos.com/committee/cert/style/2/edit/20200407023952-367736050162-c4cd5f047be86d3f1545fcf2defe5b09.png?imageView2/2/w/1920', // Sello del certificado
          greet: 'Estimado compañero Xiao Qi', // Saludo
          content:
            'Durante diciembre de 2020, por su arduo trabajo, capacidad destacada y desempeño excelente, ha sido nombrado "Mejor Empleado".↵↵                                                                                    —— Se extiende el presente certificado como incentivo', // Contenido del certificado
          signature: 'Tecnología Shenzhen Ltda.↵12 de diciembre de 2020', // Firma del certificado
          number: 'SHEN-ZHEN-20200415' // Número de certificado
      }
    }
  },

  methods: {
    onSuccess(posterUrl){
      this.posterUrl = posterUrl // Dirección base64 del póster
    },

    onCreate() {
      this.$refs.certPoster.create()
    }
  }
}
</script>
```

## Prop
| Parámetro | Descripción | Tipo | Valor por defecto |
| - | - | - | - |
| width | Ancho del certificado. Para garantizar la nitidez, se ampliará tres veces tras la generación. | `String` | `600px` |
| height | Alto del certificado. Para garantizar la nitidez, se ampliará tres veces tras la generación. | `String` | `460px` |
| certTitle | Título del certificado | `String` | `''` |
| certBackground | Fondo del certificado | `String` | `''` |
| certStamp | Sello del certificado | `String` | `''` |
| certGreet | Saludo del certificado | `String` | `''` |
| certContent | Contenido del certificado. Los saltos de línea (`\n` o `↵`) se convierten automáticamente en `<br>`, y los espacios en `&nbsp;` | `HTML` | `''` |
| certSignature | Firma del certificado. Los saltos de línea (`\n` o `↵`) se convierten automáticamente en `<br>`, y los espacios en `&nbsp;` | `HTML` | `''` |
| certNumber | Número de certificado | `String` | `''` |
| showCertGreet | Indica si se debe mostrar el saludo del certificado | `Boolean` | `false` |

## Event
| Evento | Descripción | Callback |
| - | - | - |
| success | Se activa tras la generación exitosa | imageUrl |
| fail | Se activa si la generación falla | - |

## Slot
| Nombre del slot | Descripción |
| - | - |
| main-content | Contenido principal del certificado, excluyendo el fondo |

## Licencia
`MIT`

## Finalmente
Si encuentra cualquier problema durante el uso, puede abrir un `Issue`, y también es bienvenido a enviar un `PR`.
