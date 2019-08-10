Info about open tabs is stored in Core class in tabs array. Here is object structure describing tab:

    {
        id: Number,                     // id of tab (current) to which object bound
        type: "console"|"page"|"mixed", // type of tab 
        console: Number,                // id of CONSOLE tab bound to current tab
        page: Number                    // id of PAGE tab bound to current tab
    }
