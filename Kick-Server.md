## Description

The kick server (short for sidekick) is your proxy on the cluster. It's a a Node server with your cloud platform credentials, and it's an integral part of what makes a Huxley cluster special. Without having to store your information in every service, you can automate their access to authenticated requests to your cloud provider. Services may make simple HTTP requests into the kick server and request an action. You'll never have to fuss with the AWS Console to get your services setup.

## API

> **Note**: the API is still under development and subject to change. Please see the kick-server's [Github page][kick] for up-to-date information.

The API follows the standard REST design as closely as possible.

For POST and PUT requests, the server expects a JSON payload with a `Content-Type` of `application/vnd.kick.record+json`. A GET requests yields a JSON payload with the same mime type.  

You are not required to make a kick server request from inside a service.  In fact, for testing purposes, you can simply hit the kick server with a simple `curl` request.  Here is a simple bash script that will set a record in the DNS and then poll until it has been synchronized.

### Request Data Schema:
```cson
required: ["hostname", "ip_address", "type"]
  properties:
    hostname: type: "string"
    ip_address: type: "string"
    port: type: "integer"
    type: type: "string"
```
### Creating a domain name

```bash
curl -XPOST kick.<cluster_name>.cluster:2000/records -d '{
"hostname": "<hostname>",
"ip_address": "<ip_address>",
"port": <port>,
"type": "<type>"}'
-H 'Content-Type: application/vnd.kick.record+json'
```
Where

- `<hostname>` is the hostname to be set up
- `<ip_address>` is the IP address of the host
- `<port>` is the port (only used for `SRV` records)
- `<type>` is the record type – usually `A`, sometimes `SRV`

### Retrieving a domain name and status

```bash
curl -XGET kick.<cluster_name>.cluster:2000/record/<hostname>
```

Response: 

```
{
  "hostname": "test.sparkles.cluster",
  "type": "A",
  "ip_address": "10.1.2.3",
  "status": "PENDING"
}
```

The `status` field indicates whether the record has been propagated across all DNS servers or not. It can either be `PENDING` or `INSYNC`, the latter indicating that the record has been successfully set and is currently active.

### Polling for status updates

After the record is set, it takes a while until the changes are propagated through the DNS system.
In order to make sure your settings have been made permanent, you can use the following snippet, while polls the server every 5 seconds and stops when the record status indicates the changes have been set.

```bash
until curl kick.<cluster_name>.cluster:2000/record/<hostname> | grep -o 'INSYNC'; do
  sleep 5
done
```

### Updating a domain name

```bash
curl -XPUT kick.<cluster_name>.cluster:2000/record/<hostname> -d '{
"hostname": "<new_hostname>",
"ip_address": "<ip_address>",
"port": <port>,
"type": "<type>"}' \
-H 'Content-Type: application/vnd.kick.record+json'
```

### Removing a domain name

```bash
curl -XDELETE kick.<cluster_name>.cluster:2000/record/<hostname>
```

### Posting a status update

This allows services to share their current status information.

```bash
curl -XPOST kick.<cluster_name>.cluster:2000/status-d '{
"service": "test-service", 
"application_id": "<app_id>",
"deployment_id": "<deploy_id>",
"status":"starting",
"detail": "<optional, object or string>"
}' \
-H 'Content-Type: application/vnd.kick.status+json' 
```

This information will be forwarded to the responsible Huxley API server.

**IMPORTANT**: The `status` field should be one of the following:

- `starting`
- `running`
- `failed`
- `shutting_down`
- `stopped`


### Examples

**CREATE Request**
```bash
curl -XPOST kick.fearless-panda.cluster:2000/records -d '{
"hostname": "test.fearless-panda.pandastrike.com",
"ip_address": "128.0.0.1",
"port": 3333,
"type": "A"}' \
-H 'Content-Type: application/vnd.kick.record+json'
```

**GET Request**
```
curl kick.fearless-panda.cluster:2000/record/test.fearless-panda.pandastrike.com
```

**GET Response**
```
{ zone_id: '/hostedzone/Z1DKLFJ31234',
  hostname: 'test.fearless-panda.pandastrike.com',
  type: 'A',
  ip_address: '128.0.0.1' }
```

[kick]: https://github.com/pandastrike/panda-kick