Para realizar un cambio en el estado global y/o realizar cambios en el estado global, necesitamos traer las acciones necesarias del [`feature`](https://github.com/Mettfan/don-mai/tree/main/client/src/features) al [Componente](https://github.com/Mettfan/don-mai/tree/main/client/src/Components) o [Page](https://github.com/Mettfan/don-mai/tree/main/client/src/pages) correspondiente 

* > Ejemplo: [UserDetail](https://github.com/Mettfan/don-mai/blob/main/client/src/Components/User/UserDetail/UserDetail.js) 

Importarlo en conjunto con el `dispatch` 

`import { useDispatch } from 'react-redux'`

`import { editOneUser } from '../../../features/users/userSlice'`

`function UserDetail(props) {`

    `let dispatch = useDispatch()}

Y ejecutarlo en cualquier Componente que se necesite: 

`    let changeProfileImage = (url) => {`

        console.log({id: user.id, findBy: 'image', infoUpdated: url});

        dispatch(editOneUser({id: user.id, findBy: 'image', infoUpdated: url}))

    }





