# PlayMeta 

Used in src/common/routing/RouteDefs.jsx

Takes in a destructured object consisting of a Play's meta data. Returns the Play component and applies the necessary meta tags using react-helmet.

The props used for this component is as such:

|    prop     |  type  |
|    ----     |  ----  |
|     id      | number |
|    name     | string |
| description | string |
|    path     | string |
|    cover    | string |
|  component  |  func  |