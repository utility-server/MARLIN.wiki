## How It Works

The functioning of MARLIN is straightforward and can be implemented using two distinct approaches, as depicted in the flow diagrams.

### Approach 1: Implementation Through the Application Server

In this approach, MARLIN is integrated behind the application, routing all traffic through the application’s proxy server (such as NGINX). Here’s how it works:

1. **Customer Requests**: Customers access the website and request assets (images, videos, etc.).
2. **Proxy Server**: These requests are routed through the application’s proxy server.
3. **MARLIN Module**: The proxy server forwards the asset requests to the MARLIN module.
4. **Processing and Caching**: MARLIN processes the assets, optimizing them for delivery, and stores them in the CDN cache.
5. **Delivery**: Optimized assets are delivered back to the proxy server and then to the customers.

![Implementation through application server](https://utility-server-public.s3.ap-south-1.amazonaws.com/marlin-how-it-works.drawio.png)

### Approach 2: Implementation Bypassing the Application Server

In this approach, the browser makes direct calls to MARLIN to fetch assets, bypassing the application server entirely. Here’s the process:

1. **Customer Requests**: Customers access the website and request assets (images, videos, etc.).
2. **Direct to MARLIN**: The browser sends asset requests directly to the MARLIN module.
3. **Origin Server**: MARLIN retrieves the assets from the origin server if they are not already cached.
4. **Processing and Caching**: MARLIN processes the assets, optimizing them for delivery, and stores them in the CDN cache.
5. **Delivery**: Optimized assets are delivered directly to the customers from MARLIN.

![Implementation bypassing application server](https://utility-server-public.s3.ap-south-1.amazonaws.com/marlin-how-it-works-2.drawio.png)

### CDN Integration with AWS CloudFront

In both approaches, MARLIN can be configured with or without CDN support based on your requirements. For enhanced performance and reliability, we utilize AWS CloudFront, one of the most robust CDN services available.

**Benefits of AWS CloudFront Integration**:
1. **Global Distribution**: AWS CloudFront has a vast network of edge locations worldwide, ensuring your optimized media assets are delivered quickly, no matter where your users are located.
2. **Low Latency**: By caching content closer to your users, CloudFront reduces latency, leading to faster load times and a better user experience.
3. **High Availability**: CloudFront offers high availability and redundancy, ensuring your media assets are always accessible, even during peak traffic times.
4. **Scalability**: CloudFront seamlessly scales to handle large volumes of traffic, ensuring consistent performance as your website grows.
5. **Security**: CloudFront provides advanced security features, including AWS Shield for DDoS protection, ensuring your media assets are secure.

### Utility-Client Support

MARLIN supports Utility-Client, a powerful tool that enables you to manage configurations, perform bulk operations, purge cache, and much more. This enhances the efficiency and flexibility of media asset management.

By implementing MARLIN with AWS CloudFront, you can ensure that your website delivers optimized images and videos swiftly, providing an enhanced user experience, improved SEO performance, and robust global reach.