``const makeRequest = async(url: string, params: any, navigation: any) => {``
    ``try {``
        ``const resp: any = await timeout(1000 * 30, fetch(url, params));``
        ``const isNotRefresh = url.indexOf("token/refresh") < 0;``
        ``if (resp.status === 401) { // unauthorized``
            ``let refreshResp;``
            ``if (isNotRefresh) refreshResp = await refresh(navigation);``
            ``if (refreshResp === true && isNotRefresh) { // rt is not expired``
                ``params.headers = await getHeaders(true); // update request params``
                ``const prevRequest: any = await timeout(1000 * 30, fetch(url, params));``
                ``if (checkResponse(prevRequest)) return prevRequest.json();``
                ``return prevRequest;``
            ``} else { // rt is expired``
                ``await secure.clear();``
                ``await firebase.messaging().deleteToken();``
                ``await navigation.navigate(`${ScreenPath.auth}`);``
                ``return null;``
            ``}``
        ``} else if (resp.status === 404) { // not found``
            ``return null;``
        ``}``
        ``if (checkResponse(resp)) return resp.json();``
        ``return resp;``
    ``} catch (err) {``
        ``showError(err);``
        ``return null;``
    ``}``
``};``