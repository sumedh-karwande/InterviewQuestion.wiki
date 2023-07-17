 const [userData ,setUserData] =useState([]);
	 useEffect(() => {
		fetch("https://64b4d11cf3dbab5a95c62344.mockapi.io/getApi")
	 		.then((response) => {
                 setUserData(response.data);
                console.log(response.data);
           })
 		.catch((err) => console.log(err));
	 }, []);


//  api call is succsessfully but in console.log it showing undefined
Soln
1)use axioes
useEffect(() => {
		axios("https://64b4d11cf3dbab5a95c62344.mockapi.io/getApi")
			.then((response) => {
                setUserData(response.data);
                console.log(response.data);
            })
			.catch((err) => console.log(err));
	}, []);
2)store data in 
 useEffect(() => {
		fetch("https://64b4d11cf3dbab5a95c62344.mockapi.io/getApi")
			.then((req) => req.json())
			.then((json) => setUserData(json))
			.catch((err) => console.log(err));
	}, []);

