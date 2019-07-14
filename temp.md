
import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.springframework.http.HttpStatus;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.web.access.AccessDeniedHandler;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.node.JsonNodeFactory;
import com.fasterxml.jackson.databind.node.ObjectNode;


/**
 * Handles requests for which an authenticated user was denied access.
 */
public class ExceptionForwardingAccessDeniedHandler implements AccessDeniedHandler {
	
	@Override
	public void handle(HttpServletRequest request, HttpServletResponse response, AccessDeniedException e)
			throws IOException, ServletException {
        
        ObjectNode er = JsonNodeFactory.instance.objectNode();
        er.set("exception", 
        		JsonNodeFactory.instance.objectNode().put("class", e.getClass().getSimpleName()).putPOJO("fields", e));
        response.sendError(HttpStatus.FORBIDDEN.value(), new ObjectMapper().writeValueAsString(er));
	}

}