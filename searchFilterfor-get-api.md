import { useEffect,useState } from "react";

import axios from 'axios';




const SearchFilterGetApi = ()=>{

    const [allData,setAllData] = useState([]);

const [filteredData,setFilteredData] = useState(allData);

   

    useEffect(() => {

        axios('[https://jsonplaceholder.typicode.com/albums/1/photos'](https://jsonplaceholder.typicode.com/albums/1/photos%27))

        .then(response => {

        // console.log("data",response.data)

        setAllData(response.data);

        setFilteredData(response.data);

        })

        .catch(error => {

        console.log('Error getting fake data: ' + error);

        })

        }, []);

    const handleSearch = (event) =>{

     const searchValue=event.target.value;

     let result = [];

     result = allData.filter

     if (searchValue ===''){

        setFilteredData(setAllData);

     } else {

        const searchByFilter =allData.filter((item,index)=>{

            // if(item.toLocaleLowerCase().includes(searchValue.toLocaleLowerCase())){

                if(  item.title.search(searchValue) != -1){

                    // if(  item.title.indexOf(searchValue) != -1){

             

                return item;

            }

          });

          setFilteredData(searchByFilter);

     }

     

    }

   console.log(filteredData);

    return(<>

    <input type='text' onChange={handleSearch} placeholder='Enter to search' />

    <div>

        <h4>name</h4>

    </div>

    </>);

}

export default SearchFilterGetApi;