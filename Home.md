Welcome to the react wiki!
const LogoCard = React.lazy(() => (customLogoComponent ? import('./CustomLogoCard/index') : import('./LogoCard/index')));

        <Suspense fallback={<div>Loading...</div>}>
          <LogoCard />
        </Suspense>

import React, { Suspense, PureComponent } from 'react';