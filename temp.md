import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;

/**
 * Implementation of {@code UserDetailsService} which pulls user data from a PCF User Provided Service.
 */
public class PropertyDefinedUserDetailsService implements UserDetailsService {

	private static final String DELIMITER = ";";
	
	private static final Logger log = LoggerFactory.getLogger(PropertyDefinedUserDetailsService.class);

	@Value("${application.usernames}")
	private String usernames;

	@Value("${application.passwords}")
	private String passwords;
	
	@Override
	public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {

		String usernamesArray[] = this.usernames.split(DELIMITER);
		String passwordsArray[] = this.passwords.split(DELIMITER);
		
		if (usernamesArray.length != passwordsArray.length) {
			log.error(" User Provided Service username/password count mismatch");
		} else {
			for (int i = 0; i < usernamesArray.length; i++) {
				if (username.equals(usernamesArray[i])) {
					return User.withUsername(usernamesArray[i]).password(passwordsArray[i]).roles("USER").build();
				}
			}
		}
		
		throw new UsernameNotFoundException(username);
	}
	
}
