[[damix:presentation|Guide du développeur Damix]]

** Les événements **

  * Utilisation des événements
<code>
\damix\engines\events\Event::notify('myeventlistener', array('mesParams'))
</code>

La classe doit hériter de "\damix\engines\events\EventBase", la fonction doit posséder le préfix "on" 
<code>
<?php
declare(strict_types=1);

namespace monApplication\monModule;

class maClass
	extends \damix\engines\events\EventBase
{
	public function onmyeventlistener( $params ) : void
	{
		\damix\engines\logs\Log::log( 'Mon évent ' );
	}
}
</code>

  * Déclaration des événements

Vous devez déclarer l'événement dans le fichier ''events.evt.xml''

<code>
<listener selector="monModule~maClass">
    <event name="myeventlistener" />
</listener>
</code>
